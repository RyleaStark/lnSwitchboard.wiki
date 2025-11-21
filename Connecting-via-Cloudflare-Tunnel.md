You can serve LN Address/Nostr responses on your domain using Cloudflare Tunnel, keeping your IP Address private from the public internet.

Umbrel **already** provides us with a reverse proxy for lnSwitchboard, only allowing unauthorized access from the `/.well-known/` directory.

Before getting started with this guide, you will need to Install and Configure "[Cloudflare Tunnel by Radiokot](https://apps.umbrel.com/app/cloudflared)" from the [Umbrel App Store](https://apps.umbrel.com/app/cloudflared).

## 🍳 Step-by-Step Guide

### 1. Visit Cloudflare
1. In the menu navigate to "Zero Trust".
2. Then "Networks" > "Connectors".
3. Select the node you connected with "Cloudflare Tunnel", then "Edit".

### 2. Setup a Published Application Route
1. For LNURLp/LN Address (Replace lnswitchboard_app_1 with your Umbrel LAN IP if your Cloudflare Tunnel is on another device)
<img width="1157" height="617" alt="image" src="https://github.com/user-attachments/assets/7ddd109e-638e-4c75-9433-e988e0a9d17a" />

2. For Nostr Verifications (Replace lnswitchboard_app_1 with your Umbrel LAN IP if your Cloudflare Tunnel is on another device)
<img width="1157" height="617" alt="image" src="https://github.com/user-attachments/assets/f6032552-c495-44ef-86c0-237f0ab354de" />

### ✅ You're Done!
Congratulations, you're now serving LN Addresses and Nostr Identity from your Cloudflare Tunnel!
