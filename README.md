# Flutterwave for MyBill

Cards, bank transfer, mobile money and USSD across Africa through Flutterwave. Every payment is re-verified against the Flutterwave API before an invoice is marked paid.

This is the official Flutterwave payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Flutterwave website: https://flutterwave.com
- Flutterwave API documentation: https://developer.flutterwave.com

## What it does

- Signed webhook notifications

## Supported currencies

NGN, GHS, KES, UGX, TZS, ZAR, RWF, XAF, XOF, ZMW, MWK, EGP, USD, EUR and GBP

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Flutterwave** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Flutterwave credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Secret Key | password | Yes |
| Secret Hash | password | No |
| Payment options | text | No |

- **Secret Key** — Starts with FLWSECK. Dashboard > Settings > API Keys.
- **Secret Hash** — Optional. The webhook secret hash set in Settings > Webhooks. If set, the verif-hash header must match.
- **Payment options** — Optional comma separated list such as card,banktransfer,mobilemoneyghana. Leave empty for all available.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-flutterwave/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
