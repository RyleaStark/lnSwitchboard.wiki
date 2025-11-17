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
<img width="1223" height="953" alt="image" src="https://github.com/user-attachments/assets/7b4f8bbe-a233-460e-a4db-4dc22233f004" />

### 3. Launch the Terminal

Click **Open** (for Terminal).

<img width="449" height="208" alt="image" src="https://github.com/user-attachments/assets/1c450ea6-b81c-4b5f-95c3-147c46ab53e9" />

### 4. Select the Lightning Node

In the terminal menu, choose:

```
App > Lightning Node
```
<img width="795" height="496" alt="image" src="https://github.com/user-attachments/assets/a24e561b-e3bb-4fdc-8233-eaeb83af1de2" />


### 5. Bake the Macaroon

Run the following command in the terminal:

```bash
lncli bakemacaroon invoices:write invoices:read offchain:read
```
<img width="1320" height="179" alt="image" src="https://github.com/user-attachments/assets/d342a424-1e93-4c9c-a70d-327d5c3642ec" />

This will output a long hexadecimal string — that’s your custom macaroon.

### 6. Copy the Macaroon

Select the full output and copy it to your clipboard. (Macaroon below is for example purposes)

```bash
0201036c6e6402f801030a104f1ac0b39e3fd7b2a9c4e7ac12bf9f0212104f1ac0b39e3fd7b2a9c4e7ac12bf9f031a0c696e766f696365733a7265616422076f6666636861696e3a72656164220d696e766f6
```

### 7. Paste Into lnSwitchboard

Open lnSwitchboard Settings and paste it into the macaroon field.
<img width="1105" height="650" alt="image" src="https://github.com/user-attachments/assets/f6319267-28a4-4b16-b1de-1196244b5c35" />


### ✅ You're Done!

lnSwitchboard now has the correct permissions to interact with your Lightning Node.