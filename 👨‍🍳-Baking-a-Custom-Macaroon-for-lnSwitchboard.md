Some features require a macaroon with specific permissions. Follow this guide to create a macaroon that can:

* **Create invoices** (invoices:write) 
* **Read invoices** (invoices:read)
* **List channels** (offchain:read)

This is done using the `lncli bakemacaroon` command.

## 🍳 Step-by-Step Guide

### 1. Open Umbrel

Navigate to:

```
http://umbrel.local
```

### 2. Open Advanced Settings

Go to **Settings → Advanced Settings**.

### 3. Launch the Terminal

Click **Open** (for Terminal).

### 4. Select the Lightning Node

In the terminal menu, choose:

```
App > Lightning Node
```

### 5. Bake the Macaroon

Run the following command in the terminal:

```bash
lncli bakemacaroon invoices:write invoices:read offchain:read
```

This will output a long hexadecimal string — that’s your custom macaroon.

### 6. Copy the Macaroon

Select the full output and copy it to your clipboard.

```bash
0201036c6e6402f801030a104f1ac0b39e3fd7b2a9c4e7ac12bf9f0212104f1ac0b39e3fd7b2a9c4e7ac12bf9f031a0c696e766f696365733a7265616422076f6666636861696e3a72656164220d696e766f6
```

### 7. Paste Into lnSwitchboard

Open lnSwitchboard Settings and paste it into the macaroon field.
<img width="1105" height="650" alt="image" src="https://github.com/user-attachments/assets/f6319267-28a4-4b16-b1de-1196244b5c35" />


### ✅ You're Done!

lnSwitchboard now has the correct permissions to interact with your Lightning Node.