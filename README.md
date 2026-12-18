# GEX BANK

GEX BANK is a Cloudflare Pages / GitHub web app and Telegram Mini App shell.

## Authentication
- GEX ID is the only sign-in provider.
- OAuth 2.1 Authorization Code + PKCE.
- Public client ID: \`zTqWhOWejavNIlbVgiIQWzKOjNrgCxgz\`
- Callback: \`/auth/gexid/callback\`
- No GEX ID password, OTP, Telegram bot token, or GitHub token is stored in this repository.

## Deployment
Cloudflare Pages project: \`gex-bank\`
Production branch: \`feature/gex-id-cloudflare-app\`
Output directory: repository root.

## Important
This is a demo/personal-finance learning interface, not a bank, payment provider, card issuer, remittance service, or crypto exchange. Displayed balances and market figures are illustrative. No real transfers, payments, card data collection, passport scanning, or trading are implemented.
