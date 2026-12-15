# HudaPay Downloads & Release Notes — Latest Versions

All current HudaPay applications and plugins, always at their **latest live version**.
Downloads are served from the official HudaPay website so every install is the newest build.

| Application | Latest version | Download | Platform |
|---|---|---|---|
| **HudaPay SMS** (payment SMS verification + Scam Shield) | **v3.5.5** (code 33) | [HudaPay-SMS.apk](https://hudaestore.cyou/downloads/HudaPay-SMS.apk) | Android |
| **HudaPay for WooCommerce** (payment gateway plugin) | **v1.2.1** | [hudapay-woocommerce.zip](https://hudaestore.cyou/downloads/hudapay-woocommerce.zip) | WordPress / WooCommerce |
| **HUDA Bulk SMS Sender** (order & promo SMS from your own SIM) | **v3.0.0** | [HUDA-Bulk-SMS-Sender.apk](https://hudaestore.cyou/downloads/HUDA-Bulk-SMS-Sender.apk) | Android |

> The HudaPay SMS app checks for updates automatically — installed users are prompted in-app when a new version is published, so merchants are never left on an old build.

---

## HudaPay SMS v3.5.5 — Latest

The Android companion app that powers HudaPay automatic verification. Install it on the phone that holds the merchant's bKash / Nagad / Rocket / Upay number; it forwards payment SMS securely to the HudaPay engine, which matches amount + TrxID to the order and confirms payment in seconds.

**What's in v3.5.5**
- **Scam Shield** — fake/scam payment SMS is quarantined; real payment SMS is whitelisted, so a forged message can never confirm a fake order
- Automatic payment-SMS forwarding for bKash, Nagad, Rocket & Upay
- Duplicate TrxID protection on the engine side
- In-app update prompt — new versions are forced to installed users
- Package: `com.hudapay.sms` · Version code 33 · Size ≈ 2.6 MB

**Install**
1. Download [HudaPay-SMS.apk](https://hudaestore.cyou/downloads/HudaPay-SMS.apk) on the merchant phone.
2. Allow installation from your browser if Android asks.
3. Open the app, sign in with your HudaPay merchant account and grant SMS permission.
4. Send a test payment to your own number and watch it verify automatically.

**Requirements:** Android phone with the merchant SIM; active HudaPay subscription (3-day free trial on every plan).

---

## HudaPay for WooCommerce v1.2.1 — Latest

Accept bKash, Nagad, Rocket and Upay payments on a WordPress/WooCommerce store with automatic SMS-based verification through the HudaPay engine. Creates a payment session at checkout, verifies payments via signed webhooks, manual TrxID verification and status polling.

**Install**
1. Download [hudapay-woocommerce.zip](https://hudaestore.cyou/downloads/hudapay-woocommerce.zip).
2. WordPress admin → Plugins → Add New → Upload Plugin → choose the ZIP → Install → Activate.
3. WooCommerce → Settings → Payments → HudaPay → enter your HudaPay API credentials from the merchant dashboard.
4. Place a test order and pay to your own number to confirm automatic verification.

**Requirements:** WordPress + WooCommerce; active HudaPay subscription; HudaPay SMS app on the merchant phone.

---

## HUDA Bulk SMS Sender v3.0.0 — Latest

Send order updates and offers to your customers from your own phone SIM — no masking/brand sender ID needed, no per-SMS gateway bill beyond your SIM balance.

**Features**
- WooCommerce customers sync (registered + guest buyers) with search and filters
- **Auto SMS on order** — placed / received / confirmed / delivered events, each switchable
- Ready Bangla templates with your store link built in
- CSV/contact import with `{name}` personalisation, templates, history
- Dual-SIM selection, adjustable send gap, schedule, Safe Mode, STOP/blacklist
- Sent vs Delivered shown separately (Bangladeshi operators often send no delivery report for personal-SIM SMS — Sent is the reliable signal)
- Package: `com.hudapay.bulksms`

**Install**
1. Download [HUDA-Bulk-SMS-Sender.apk](https://hudaestore.cyou/downloads/HUDA-Bulk-SMS-Sender.apk).
2. Grant SMS, Contacts and Phone permissions.
3. Paste your API key (WordPress admin → Bulk SMS) in the app's Auto SMS screen and enable it.
4. Send a test SMS to your own number first.

**Note:** SMS goes from your own SIM number; a safe volume is roughly 100–300 messages/day. Keep the phone on and charged.

---

## Support

- **Website:** [hudaestore.cyou](https://hudaestore.cyou) · **Store:** [hudaestore.com](https://hudaestore.com)
- **Email:** info@hudaestore.com
- **HudaPay** (hudaestore.cyou), powered by HUDA e-STORE, Dhaka, Bangladesh — serving Bangladesh since 2020.
