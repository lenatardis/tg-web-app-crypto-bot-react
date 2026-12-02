# Wallet Bot: Telegram Mini App

Front-end of a crypto wallet bot, built as a **Telegram Mini App** (Web App) that opens inside Telegram.

> **Demo only.** No backend is connected. All balances, transactions, addresses and IDs are fictional.

## Live

- **In Telegram:** [@avreactbot](https://t.me/avreactbot) opens this app. It's served from [velvety-nasturtium-4d32fc.netlify.app](https://velvety-nasturtium-4d32fc.netlify.app)
- **In a browser, no Telegram needed:** [lenatardis.github.io/wallet-bot-demo](https://lenatardis.github.io/wallet-bot-demo/) ([source](https://github.com/lenatardis/wallet-bot-demo))

## Screens

Main · Wallet (deposit, withdraw, QR, deposit addresses) · Pro (spot, exchange) · Manager (crypto / fiat) · History (orders, transactions) · Account & 2FA verification flow

## Stack

React 18 · React Router 6 · Redux Toolkit · MUI date pickers · SCSS modules · Vite · [Telegram Web App API](https://core.telegram.org/bots/webapps)

## Telegram integration

- `index.html` loads `telegram-web-app.js`. The `useTelegram` hook (`src/hooks/useTelegram.js`) wraps `window.Telegram.WebApp` and returns `tg` and the current `user`.
- `App.jsx` calls `tg.ready()` and `tg.expand()` on load. The QR buttons (Main header, Withdraw) open Telegram's native scanner through `tg.showScanQrPopup`.
- Outside Telegram, `window.Telegram.WebApp` has no user data. Use the [web demo](https://lenatardis.github.io/wallet-bot-demo/) to view the app in a browser.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev       # dev server
npm run build     # production build into build/
npm run preview   # serve the production build locally
```

## Deploy

Netlify builds from `master` (see `netlify.toml`: `npm run build`, publish `build/`, Node 22).
