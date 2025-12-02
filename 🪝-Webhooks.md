Think of a webhook as a doorbell for your other apps. Every time a Lightning payment settles for a handle you’ve attached a webhook to, lnSwitchboard rings that bell by sending a tiny JSON package to each URL you list. Your downstream service can then celebrate, update a database, send a DM, or whatever automation you dream up. (Works great with n8n!)

## When we send it

1. Someone pays `local_part@domain` (tags like `local_part+vip` count too).
2. The invoice settles on your Lightning node.
3. Our background worker looks up the matching override, finds every webhook URL you configured, and POSTs the payload below to each one.

If anything goes wrong (timeout, 4xx/5xx), we log the failure and will retry 5 times over a 10 minute period. (You can adjust the retry behaviour in settings).

## Example payload

```
POST https://hooks.example.com/payments
User-Agent: lnSwitchboard/0.1.2
Content-Type: application/json
X-LnSwitchboard-Event: payment.settled
X-LnSwitchboard-Version: 0.1.2
X-LnSwitchboard-Address-Id: 6b28d3c6-2cf5-4c87-97d6-0a9d38b2df2c
```

```json
{
  "event": "payment.settled",
  "source": "lnswitchboard",
  "version": "0.1.2",
  "address_id": "6b28d3c6-2cf5-4c87-97d6-0a9d38b2df2c",
  "ln_address": "pay+alice@testserver",
  "local_part": "pay",
  "username": "pay+alice",
  "tag": "alice",
  "domain": "testserver",
  "amount_msat": 42000,
  "amount_sat": 42,
  "payment_hash": "4c51…e9af",
  "payment_request": "lnbc42000n1psample",
  "settled_at": "2024-05-01T12:34:56.789012+00:00",
  "comment": "pizza time",
  "payer_data": {
    "name": "Alice"
  },
  "payer_data_raw": "{\"name\":\"Alice\"}",
  "verify_url": "https://testserver/.well-known/lnurlp/pay/verify/4c51…e9af",
  "invoice_event_id": 137,
  "request_log_id": 912
}
```

All fields are JSON strings or numbers, so they’re easy to parse in any language.

## Field-by-field cheat sheet

| Field | What it means |
| --- | --- |
| `event` | Always `payment.settled` so you can filter multiple webhook types in the future. |
| `source` | Stays `lnswitchboard`; handy if you aggregate events from different apps. |
| `version` | lnSwitchboard version that fired the webhook. |
| `address_id` | Internal UUID of the LN address override, useful if you hit our API later. |
| `ln_address` | Full handle that got paid. Includes any `+tag`. |
| `local_part` | Base handle without the domain (e.g., `pay`). |
| `username` | Whatever the payer typed before the domain (may include `+tag`). |
| `tag` | The part after `+` when the payer uses tags. `null` when there isn’t one. |
| `domain` | Host the payer reached (after proxy headers). |
| `amount_msat` | Payment size in millisats (exact value from the invoice). |
| `amount_sat` | Same amount rounded to sats for quick math. |
| `payment_hash` | 32-byte hex hash that uniquely identifies the invoice. |
| `payment_request` | BOLT11 invoice string. Lets you reconcile with other systems. |
| `settled_at` | ISO-8601 timestamp (UTC) when we marked the invoice settled. |
| `comment` | Payer’s note (LUD-12) if they provided one; otherwise `null`. |
| `payer_data` | Parsed JSON object from LUD-18 if your settings required/allowed it. |
| `payer_data_raw` | Original string we received, useful if you need the untouched payload. |
| `verify_url` | Direct link to lnSwitchboard’s `verify` endpoint for this invoice. |
| `invoice_event_id` | Row ID inside our `invoice_events` table (also visible via `/api/invoices`). |
| `request_log_id` | Matching row ID in the request log (what `/api/logs/recent` uses). |

### Headers we add

| Header | Why it exists |
| --- | --- |
| `User-Agent` | Always `lnSwitchboard/<VERSION>`. |
| `X-LnSwitchboard-Event` | Mirrors the `event` field; makes it easy to route traffic in your gateway. |
| `X-LnSwitchboard-Version` | Same as `version` in the payload for quick filtering at the edge. |
| `X-LnSwitchboard-Address-Id` | The UUID again, but in the header so you can shunt events without parsing JSON. |

## Tips for building a receiver

- **Accept JSON:** we always POST `Content-Type: application/json`.
- **Respond fast:** finish within a couple seconds so we know the delivery reached you. Retries are limited to 5 times over a 10 minute period.
- **Verify if needed:** the `verify_url` returns `settled`/`preimage` straight from your LND node, which is perfect if you need a belt-and-suspenders check.
- **Secure the endpoint:** keep it behind HTTPS, randomize the URL, or add filters on your reverse proxy to reject POST requests that do not contain the correct headers.

Once you’ve set a webhook on an address, every settled payment (tags included) will trigger this payload. That’s all there is to it, doorbell rung, automation triggered. Have fun!

## NGINX Example: Securing Your Webhook Endpoint

```bash
    location = /events/lnswitchboard/settle {

        # Require POST method
        if ($request_method != POST) {
            return 405;
        }

        # Required headers must exist
        if ($http_x_lnswitchboard_address_id = "") {
            return 400;
        }

        if ($http_x_lnswitchboard_version = "") {
            return 400;
        }

        if ($http_x_lnswitchboard_event = "") {
            return 400;
        }

        if ($http_user_agent = "") {
            return 400;
        }

        # Ensure x-lnswitchboard-version >= 0.1.2
        if ($http_x_lnswitchboard_version < "0.1.2") {
            return 426;  # Upgrade Required
        }

        # Enforce correct event type
        if ($http_x_lnswitchboard_event != "payment.settled") {
            return 403;
        }

        # Optional: enforce minimal user-agent format
        if ($http_user_agent !~ "^lnSwitchboard\/") {
            return 403;
        }

        # ---- PROXY TO BACKEND ----
        proxy_pass http://127.0.0.1:222;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
```
