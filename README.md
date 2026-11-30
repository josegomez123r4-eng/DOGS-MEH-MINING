# DOGS MEH — Telegram Mini App

Gaming/meme-themed mining app for the DOGS MEH community.

## Current repository status

This repository contains an initial frontend adaptation of the ARNOLD interface. The original ARNOLD repository and its production services have not been modified.

## Important: not production-ready

The frontend still contains integration placeholders. Before running a real test or deployment, create and configure DOGS MEH's own:

- Supabase project, database schema, migrations, Edge Functions and secrets
- Telegram bot and Mini App URL
- TonConnect manifest URL and DOGS MEH token master address
- Treasury wallet and payment/payout verification services
- Official community and support channel links

No ARNOLD Supabase project, treasury address, jetton master, bot token or production endpoint should be reused. Do not add secrets or private keys to this repository.

The sale, mining, referral, task and wallet-verification backend has **not** been migrated yet. The frontend is therefore a scaffold, not a working earning or payment product.

## Local development

```bash
npm install
npm run dev
```

Build check:

```bash
npm run build
```
