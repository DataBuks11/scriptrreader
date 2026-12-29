# ScriptReader (LoveWithTrade)

A multi-user SaaS platform for automated cryptocurrency trading on Binance (Spot and USDT-M/COIN-M Futures), driven by Pine Script strategies.

**Live:** [lovewithtrade.com](https://www.lovewithtrade.com) · [scriptrreader.lovable.app](https://scriptrreader.lovable.app)

> Full architecture and module documentation lives in [`PROJECT_DOCUMENTATION.md`](./PROJECT_DOCUMENTATION.md).

## What it does

- **Pine Script engine** — admin- and user-created Pine Scripts evaluated in real time against market data, with automated buy/sell execution on Binance via HMAC-signed API calls
- **Bot types** — indicator-driven trading bots and a market-maker module (dual-side quoting, dynamic spreads, inventory balancing); copy-trading and portfolio/DCA bots are planned
- **Live market data** — continuous polling across timeframes (1m–1M), candlestick/trading charts, and signal previews
- **Accounts & roles** — Supabase auth with role-based user/admin dashboards, multi-device session control with automatic revocation
- **Wallet, subscriptions & credits** — wallet management, subscription/payment handling, and a coin-credit system for trade execution
- **Telegram integration** — bot for channel-membership verification
- **Realtime updates** — trade and account updates streamed through Supabase Realtime

## Tech stack

- **Frontend:** React 18, Vite, TypeScript, Tailwind CSS, shadcn/ui (Radix), React Router, TanStack Query, Recharts, lightweight-charts
- **Backend:** Supabase (Postgres, Auth, Realtime, Row Level Security) with Edge Functions for the Pine Script engine, Binance REST/WebSocket proxies, Telegram bot, and bot auto-stop
- **Deployment:** Vercel

## Run locally

```sh
git clone https://github.com/DataBuks11/scriptrreader.git
cd scriptrreader
npm install
npm run dev
```

You will need a Supabase project configured for the app (see `supabase/` for schema/functions) and your own Binance API keys entered through the app's API-key form. Copy your environment values into a local `.env` file — never commit it.

Other scripts: `npm run build`, `npm run preview`, `npm run lint`, `npm test`.

## Disclaimer

Automated trading carries significant financial risk. This software is provided as-is; test strategies thoroughly before connecting real funds.
