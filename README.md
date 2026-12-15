<div align="center">

# HudaPay

![HudaPay logo](assets/hudapay-logo.png)

### Bangladesh's Payment Automation Platform

**Accept bKash, Nagad, Rocket & Upay on your own numbers — verified automatically.**

[![Website](https://img.shields.io/badge/Website-hudaestore.cyou-FFC428?style=for-the-badge)](https://hudaestore.cyou)
[![Platform](https://img.shields.io/badge/Platform-Bangladesh-006A4E?style=for-the-badge)](#)
[![Trial](https://img.shields.io/badge/Free_Trial-3_Days-7B2FFF?style=for-the-badge)](https://hudaestore.cyou)
[![WooCommerce](https://img.shields.io/badge/WooCommerce-Plugin-96588A?style=for-the-badge)](#)

Built by [HUDA e-STORE](https://hudaestore.com) · Dhaka, Bangladesh

</div>

---

## What is HudaPay?

HudaPay lets Bangladeshi merchants accept mobile-banking payments on their **own** bKash, Nagad, Rocket and Upay numbers. Customers pay exactly as they always do; HudaPay verifies each payment automatically and confirms the order — **the money never passes through HudaPay**, and merchants never have to check payment screenshots by hand again.

## Features

- **Own-number payments** — funds land directly in the merchant's own mobile-banking account
- **Automatic verification** — payment SMS matched to the payment session within seconds
- **Duplicate TrxID protection** — the same transaction can never confirm two orders
- **Scam Shield** — fake and scam payment SMS are quarantined; real payment SMS is whitelisted
- **20 premium payment-page themes** — mobile-first hosted checkout, fully brandable
- **WooCommerce plugin** — drop-in gateway for WordPress stores
- **Public API + webhooks** — integrate any website or app, get instant order callbacks
- **Merchant dashboard** — live sales figures, payment history, brand management
- **Android SMS companion app** — forwards payment SMS securely to the verification engine
- **Simple pricing** — monthly subscription with a 3-day free trial, no per-transaction percentage

## How it works

1. A merchant subscribes and connects their own mobile-banking numbers.
2. A customer pays to the merchant's own bKash / Nagad / Rocket / Upay number from the hosted payment page.
3. The Android SMS companion app on the merchant's phone forwards the payment SMS to the HudaPay engine.
4. The engine matches the amount and payment session, blocks duplicate TrxIDs, and fires a webhook/callback to confirm the merchant's order.

## Payment methods

`bKash` · `Nagad` · `Rocket` · `Upay` · `Bangla QR` — the exact methods shown on each merchant's payment page apply.

## Requirements

- A Bangladeshi mobile-banking account (bKash / Nagad / Rocket / Upay) in the merchant's own name
- An Android phone for the SMS companion app (the number that receives payment SMS)
- For WooCommerce: WordPress + WooCommerce with the HudaPay plugin installed
- For custom sites: any stack that can call a REST API and receive webhooks

## Installation

1. Create your merchant account at [hudaestore.cyou](https://hudaestore.cyou) and start the 3-day free trial.
2. Add your receiving numbers for each payment method you want to accept.
3. Install the **HudaPay SMS app** on the Android phone that receives payment SMS, and sign in with your merchant account.
4. Connect your store:
   - **WooCommerce** — install the HudaPay plugin, enter your API credentials, enable the gateway.
   - **Custom website/app** — use the public API to create payment sessions and listen for webhooks.

## Downloads

- HudaPay SMS app (Android): https://hudaestore.cyou/downloads/HudaPay-SMS.apk
- HudaPay WooCommerce plugin: https://hudaestore.cyou/downloads/hudapay-woocommerce.zip

## Configuration

- **Brands** — run multiple stores/brands under one merchant account, each with its own numbers and theme
- **Themes** — pick from 20 premium payment-page themes (plan-dependent)
- **Verification** — SMS patterns and matching rules are pre-set for every gateway; merchants only enter their receiving number
- **Webhooks** — order-confirmation callbacks to your server with signed payloads

## Security

- Payments go directly to the merchant's own numbers — HudaPay never holds merchant funds
- Duplicate TrxID blocking and amount/session matching prevent fake confirmations
- Scam Shield quarantines scam SMS before it can affect verification
- API credentials are merchant-specific; keep them secret and never commit them to source control

## Support

- Website: [hudaestore.cyou](https://hudaestore.cyou)
- Email: info@hudaestore.com
- WhatsApp: 01948872605
- Built by [HUDA e-STORE](https://hudaestore.com) — Trusted Digital Store in Bangladesh

## License

Proprietary — © HUDA e-STORE. All rights reserved. The HudaPay platform, SMS app and plugins are provided to subscribed merchants under the terms at [hudaestore.cyou](https://hudaestore.cyou).
