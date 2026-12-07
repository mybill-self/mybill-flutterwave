# Flutterwave integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `flutterwave`
- Class: `Modules\PaymentGateways\Flutterwave\FlutterwaveGateway`
- Installed path: `modules/payment-gateways/flutterwave/FlutterwaveGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `secret_key` (password), required — Secret Key. Starts with FLWSECK. Dashboard > Settings > API Keys.
- `secret_hash` (password) — Secret Hash. Optional. The webhook secret hash set in Settings > Webhooks. If set, the verif-hash header must match.
- `payment_options` (text) — Payment options. Optional comma separated list such as card,banktransfer,mobilemoneyghana. Leave empty for all available.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
