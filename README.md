# DeraView

DeraView is an independent browser-based market charting workspace inspired by professional trading terminals.

## Current foundation
- Responsive dark charting workspace
- Binance Spot public REST candles and live WebSocket updates
- Candlestick, line, area, and OHLC bar chart modes
- 1m, 5m, 15m, 1h, 4h, 1d, and 1w intervals
- SMA 20 / 50 / 200 overlays
- Volume histogram
- Horizontal price lines and two-point trend lines
- Watchlist and 24-hour market summary
- Save chart preferences in browser localStorage

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server. Internet access is required for the chart library CDN and Binance public market endpoints.

## Deploy
Import this repository into Vercel as a static site. No build command is required; use the repository root as the output directory.

## Notes
This is an initial charting foundation, not a full TradingView replacement yet. It uses public Binance Spot market data and currently does not include accounts, cloud-synced layouts, broker execution, alerts, backtesting, or the full indicator/drawing catalog. Do not treat displayed data or indicators as financial advice.

## Roadmap
1. Multi-chart layouts, symbol search, exchange/data-source adapters
2. Indicator library (RSI, MACD, Bollinger Bands, VWAP, ATR, Stochastic, Ichimoku)
3. Drawing suite (rays, channels, Fibonacci tools, rectangles, text, measurement)
4. Alerts, templates, and cloud-saved workspaces
5. Economic calendar, news, screener, replay mode, and strategy testing
6. Authentication, user settings, and secure backend
