# DeraView

DeraView is an independent browser-based market charting workspace inspired by professional trading terminals. It is not affiliated with TradingView and does not copy its proprietary code or assets.

## Current features
- Responsive dark charting workspace
- Binance Spot public REST candles and live WebSocket updates
- Candlestick, line, area, and OHLC bar chart modes
- 1m, 5m, 15m, 1h, 4h, 1d, and 1w intervals
- SMA 20 / 50 / 200, EMA 20, Bollinger Bands, VWAP, RSI, and MACD
- Volume histogram and separate lower indicator pane
- Horizontal line, trend line, Fibonacci Retracement, Fibonacci Extension, rectangle, click-point brush, and Long/Short price levels
- Two-chart layout (BTCUSDT primary and ETHUSDT secondary)
- Browser price alerts with optional desktop notifications
- Basic USDT crypto screener ranked by absolute 24-hour percentage move and filtered by quote volume
- Watchlist and 24-hour market summary
- Save chart preferences in browser localStorage

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server. Internet access is required for the Lightweight Charts CDN and Binance public market endpoints.

## Deploy
The repository is connected to Vercel. The production alias is https://deraview.vercel.app. Pushes to the `main` branch trigger deployments.

## Current limitations
- The brush is click-point based rather than freehand pointer drawing.
- Long/Short Position currently marks entry, stop, and target price levels; it is not yet a full risk/reward position box with drag handles.
- Multi-chart currently displays BTCUSDT and ETHUSDT; chart layout customization and independent symbol controls are future work.
- Screener is a lightweight Binance Spot 24-hour scanner, not a full multi-exchange or technical-condition screener.
- Alerts run in the open browser tab; server-side/push alerts are not implemented.
- No account system, cloud-synced layouts, broker execution, backtesting, or economic calendar is included yet.

## Safety
Market data and indicators are informational only and may be delayed, unavailable, or affected by exchange/API connectivity. DeraView does not execute trades and is not financial advice.
