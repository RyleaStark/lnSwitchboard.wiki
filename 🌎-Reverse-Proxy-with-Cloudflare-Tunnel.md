You can use **Cloudflare Tunnel** to safely serve your LN Address and Nostr verification from your own domain — **without ever exposing your home IP address**.

Good news: **Umbrel already includes a reverse proxy** that only exposes the `/.well-known/` folder for apps like lnSwitchboard. So all we need to do is point Cloudflare Tunnel at it.

Before starting, make sure you've installed **Cloudflare Tunnel by Radiokot** from the Umbrel App Store:
👉 [https://apps.umbrel.com/app/cloudflared](https://apps.umbrel.com/app/cloudflared)

---

## 🍳 Step-by-Step Guide

### 1. Go to Cloudflare

Think of Cloudflare as the mailbox for your domain.

1. Log in at Cloudflare.com
2. On the left menu, click **Zero Trust**
3. Go to **Networks → Connectors**
4. Find the connector that your Umbrel is using
5. Click **Edit**

---

### 2. Create a "Published Application Route" (This tells Cloudflare where to send requests)

You're basically saying:

> "Hey Cloudflare, when someone asks for my Lightning Address or Nostr file, send them to my Umbrel app."

#### LNURLp / Lightning Address

If your Cloudflare Tunnel runs on another device, replace `lnswitchboard_app_1` with your **Umbrel LAN IP**.

<img width="1157" height="617" alt="LNURLp" src="https://github.com/user-attachments/assets/7ddd109e-638e-4c75-9433-e988e0a9d17a" />

---

#### Nostr Verification

Same idea — just a different path.

If your Cloudflare Tunnel runs on another device, replace `lnswitchboard_app_1` with your **Umbrel LAN IP**.

<img width="1157" height="617" alt="nostr" src="https://github.com/user-attachments/assets/f6032552-c495-44ef-86c0-237f0ab354de" />

---

## 🎉 You're Done!

You’re now serving **Lightning Addresses** and **Nostr identity** through Cloudflare Tunnel — safely and privately.

Your node stays hidden.
Your domain stays clean.
Your sats keep flowing. ⚡️
