# Wallet Bot: Telegram Mini App

[![CI](https://github.com/lenatardis/tg-web-app-crypto-bot-react/actions/workflows/ci.yml/badge.svg)](https://github.com/lenatardis/tg-web-app-crypto-bot-react/actions/workflows/ci.yml)

Front-end of a crypto wallet bot, built as a **Telegram Mini App** that opens inside Telegram: wallet balances, deposits and withdrawals, coin exchange, spot trading and history.

> **Demo only.** No backend is connected. All balances, transactions, addresses and IDs are fictional. Actions you take (orders, exchanges, withdrawals) change the demo data until you reload.

## Try it

- **In Telegram:** [@avreactbot](https://t.me/avreactbot), tap the menu button. The app is served from [Netlify](https://velvety-nasturtium-4d32fc.netlify.app).
- **In a browser, no Telegram needed:** [lenatardis.github.io/wallet-bot-demo](https://lenatardis.github.io/wallet-bot-demo/) ([source](https://github.com/lenatardis/wallet-bot-demo))

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/main.png" width="200" alt="Main"><br>Main</td>
    <td align="center"><img src="docs/screenshots/wallet.png" width="200" alt="Wallet"><br>Wallet</td>
    <td align="center"><img src="docs/screenshots/exchange.png" width="200" alt="Exchange"><br>Exchange</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/spot.png" width="200" alt="Spot trading"><br>Spot trading</td>
    <td align="center"><img src="docs/screenshots/pair-picker.png" width="200" alt="Pair picker"><br>Pair picker</td>
    <td align="center"><img src="docs/screenshots/history.png" width="200" alt="Order history"><br>Order history</td>
  </tr>
</table>

## What you can do

- **Wallet:** balances per coin with their value; search and filter; deposit addresses with QR codes; withdrawal with amount checks, fee and 2FA step.
- **Exchange:** swap between coins at a consistent rate, with balance checks.
- **Spot:** pick a trading pair (search, filters, favourites), buy or sell with a slider. Market orders fill at once and move balances; limit orders wait in *Open orders* and can be cancelled.
- **History:** orders and transactions, including the ones you just made, with filters by type, period, pair or coin.
- **Account:** settings menu and a 2FA setup flow.

## How it's built

React 18 · Redux Toolkit · React Router 7 (lazy-loaded routes) · SCSS modules · MUI date fields · Vite · Vitest · [Telegram Mini Apps API](https://core.telegram.org/bots/webapps)

- **One demo data model.** `src/data/market.js` holds fictional coin prices; every rate, total and balance value in the app is derived from it, so all screens agree. Balances, orders and transactions live in the Redux store (`src/store/user-slice.js`), and actions like `placeOrder`, `executeExchange` and `withdraw` update them.
- **Telegram integration.** `index.html` loads `telegram-web-app.js`; the `useTelegram` hook wraps `window.Telegram.WebApp`. The app calls `ready()` and `expand()` on start, opens Telegram's native QR scanner, and sizes itself to Telegram's visible viewport (`--tg-viewport-stable-height`, falling back to `100dvh` in browsers).
- **Small first load.** Every page except Main is a separate chunk loaded on demand.
- **Tests.** Vitest covers the market maths and the store actions; GitHub Actions runs the tests and a production build on every push.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev       # dev server
npm test          # unit tests (npm run test:watch to keep them running)
npm run build     # production build into build/
npm run preview   # serve the production build locally
```

## Deploy

Netlify builds from `master` (see `netlify.toml`: `npm run build`, publish `build/`, Node 22). The browser version lives in [wallet-bot-demo](https://github.com/lenatardis/wallet-bot-demo), a copy of this app with hash routing for GitHub Pages.
