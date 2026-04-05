# MarketSim Pro — Trading Dashboard

A professional-grade, fully simulated stock & crypto trading terminal built as a single HTML file with embedded CSS and JavaScript.

---

## 🚀 Features

### Implemented

| Feature | Description |
|---|---|
| **Live Price Simulation** | Real-time random walk simulation for 10 assets (stocks + crypto), updating every second |
| **Interactive Line Chart** | Animated Chart.js chart with gradient fill, green/red color depending on daily trend |
| **Asset Selector** | Quick-switch between BTC, ETH, AAPL, TSLA, NVDA, SOL via header buttons |
| **Portfolio Tracker** | Total value, daily P&L, % change, individual holdings with unrealized P&L |
| **Order Panel** | Buy/Sell tabs, Market / Limit / Stop order types, quantity input, fee estimation, one-click execution |
| **Market Overview Table** | All 10 assets sorted by absolute change %, with sparkline mini-charts, volume bars, and live prices |
| **Trade History** | Scrollable log of all executed trades with timestamp, side, price, qty, and realized P&L |
| **Market Sentiment Gauge** | Fear & Greed style SVG gauge (0–100), with sub-indicators for volatility, momentum, volume, trend |
| **News Ticker** | Auto-scrolling randomized financial headlines at the bottom, refreshed every 60s |
| **Session Statistics** | Total trades, buy/sell counts, total volume, realized P&L, best trade, win rate |
| **Toast Notifications** | Contextual success/error/info popups on trade execution |
| **Keyboard Shortcuts** | `B` = switch to Buy, `S` = switch to Sell, `Enter` = execute order |
| **Dark Terminal Theme** | Deep navy/black with neon green & cyan accents, glassmorphism cards |
| **Fully Responsive** | Adapts to mobile, tablet, and desktop viewports |

---

## 🗂️ Project Structure

```
index.html    ← Single file: all HTML, CSS, and JavaScript embedded
README.md     ← This file
```

---

## 📊 Simulated Assets

| Symbol | Name | Type |
|---|---|---|
| BTC | Bitcoin | Crypto |
| ETH | Ethereum | Crypto |
| SOL | Solana | Crypto |
| BNB | BNB | Crypto |
| AAPL | Apple Inc | Stock |
| TSLA | Tesla Inc | Stock |
| NVDA | NVIDIA | Stock |
| AMZN | Amazon | Stock |
| MSFT | Microsoft | Stock |
| GOOGL | Alphabet | Stock |

---

## ⚙️ How It Works

- **Price engine**: Random walk with per-asset volatility parameters, updating every 1 second
- **Portfolio**: Starts with $10,000 cash, tracks average buy prices and unrealized P&L
- **Orders**: Fee = 0.1% of order value; supports market, limit, and stop types (limit/stop execute at the specified price)
- **Sentiment**: Slowly drifts 0–100 with market momentum influence
- **All data is 100% simulated** — no real APIs, no auth, no backend

---

## 🔧 Potential Next Steps

- Add candlestick (OHLC) chart mode
- Add portfolio allocation pie chart
- Add price alerts / notifications
- Add multiple chart timeframes (1m, 5m, 1h, 1D)
- Persist session data using `localStorage`
- Add order book simulation
- Add more assets (commodities, forex)
- Dark/light theme toggle
