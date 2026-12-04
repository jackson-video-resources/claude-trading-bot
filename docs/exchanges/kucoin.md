# KuCoin — API Key Setup

## What you'll get
- API Key
- Secret Key
- Passphrase (you create this yourself)

---

## Steps

1. Log into your KuCoin account at kucoin.com
2. Click your profile icon (top right) → **API Management**
3. Click **Create API**

### Fill in the details

- **API Name** — something like `claude-trading`
- **API Passphrase** — create one yourself. This is not your account password. Write it down immediately — you cannot see it again after leaving this screen.
- **Permissions:**
  - **General** — ON ✓
  - **Trade** — ON ✓
  - **Futures** — OFF
  - **Transfer** — **OFF**
  - **Withdrawal** — **OFF** — never turn this on
- **IP Whitelist** — ON ✓
  - Click **Add**
  - Google "what is my IP address", copy it, paste it in

4. Click **Next** and complete your 2FA verification

### Copy your credentials

Your **API Key** and **Secret** appear on screen.

> ⚠️ The Secret is only shown once. Copy it immediately and save it somewhere safe.

---

## Paste into your .env

```
API_KEY=your_api_key_here
API_SECRET=your_secret_here
API_PASSPHRASE=your_passphrase_here
```

Set `EXCHANGE=kucoin`. This bot trades spot only.

---

## Notes

- Create the key from your spot account; this bot trades spot only
