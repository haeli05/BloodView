<div align="center">

<img src="assets/brand/BloodView-512-rounded.png" alt="BloodView" width="128">

# BloodView

Native GPU market charting desktop app written entirely in [Blood](https://github.com/anomalyco/blood), with live TradingView subscription streaming.

![Blood 0.0.22](https://img.shields.io/badge/Blood-0.0.22-C81018)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-141414)](LICENSE.md)
![Platform: macOS Apple Silicon](https://img.shields.io/badge/Platform-macOS%20Apple%20Silicon-lightgrey)

</div>

## Why BloodView

- **Pure Blood, native GPU.** Built directly on Blood `0.0.22` and its Metal-backed `pkg/ui` renderer with zero Electron, web views, or garbage collection.
- **First-class TradingView live data.** Connects over Blood's pure-Blood TLS 1.3 WebSocket client (`pkg/http` + `pkg/tls`) to your TradingView subscription stream (`prodata.tradingview.com`) or falls back cleanly to anonymous free/delayed data (`data.tradingview.com`).
- **Local and private.** Watchlists, drawings, alerts, Pine scripts, and cached candles live in local SQLite (`pkg/bsqlite`); credentials stay in the macOS Keychain (`ui.desktop.CredentialHost`).
- **Capability-scoped packages.** Pure math, bar synthesis, axis layout, indicators, and alert logic declare zero host capabilities.
- **MITNC-1.0 licensed.** See [LICENSE.md](LICENSE.md).

## TradingView Subscription Live Data

BloodView supports three authentication modes for TradingView data:

1. **Session cookies (`sessionid` + optional `sessionid_sign`):** Exchanges your active web session against `https://www.tradingview.com/chart/` for your account's live `auth_token`, username, and plan tier, then connects to `wss://prodata.tradingview.com/socket.io/websocket`. If TradingView serves a bot or Cloudflare challenge, BloodView fails cleanly and asks for a direct `auth_token` instead of attempting to bypass it.
2. **Direct `auth_token` JWT:** Connects straight to `wss://prodata.tradingview.com/socket.io/websocket` with your token.
3. **Anonymous fallback:** Uses `unauthorized_user_token` on `wss://data.tradingview.com/socket.io/websocket` (free/delayed feed).

Configure credentials in the in-app TradingView Settings modal (saved to the macOS Keychain under service `dev.bloodview.tradingview`) or override them with environment variables:

```sh
export BLOODVIEW_TV_SESSIONID="your_sessionid"
export BLOODVIEW_TV_SESSIONID_SIGN="your_sessionid_sign"   # optional
export BLOODVIEW_TV_AUTH_TOKEN="your_auth_token_jwt"       # alternative to cookies
export BLOODVIEW_NO_KEYCHAIN=1                             # disable Keychain for dev/tests
```

Live symbol search uses TradingView's symbol search v3 REST endpoint, alongside public Binance and Yahoo Finance fallbacks.

## Planned & In-Progress Features

BloodView is currently being built out across staged Blood workspace waves:

- **Charting:** Candles, Hollow Candles, Heikin Ashi, OHLC Bars, Line, Area, and Renko charts; multi-pane layouts (`1x1`, `1x2`, `2x1`, `2x2`); TradingView-style price and time axes; Trendline, Horizontal Line, Fibonacci Retracement, and Price Range drawings.
- **Indicators & Pine Script:** Built-in SMA, EMA, Bollinger Bands, VWAP, RSI, MACD, ATR, and Volume indicators, plus a local Pine Script v6 subset engine.
- **Live Workflows:** Streaming watchlists (`qsd` ticks), price alerts (cross above, cross below, crossing), and paper trading with live unrealized PnL.
- **Native Desktop Shell:** GPU triangle-mesh rendering via `v.tris` (no `v.canvas` triangle cap), `⌘K` symbol picker, TradingView Settings modal, Pine Studio drawer, and `--smoke-tv <SYMBOL>` headless CLI check.

## Workspace Architecture

| Package | Role | Host Capabilities |
| --- | --- | --- |
| `pkg/market-core` | Core market types (`DataSource`, `Timeframe`, `SymbolId`, `Kline`, `Quote`, `Listing`, `TvCredentials`), UTC calendar, price formatting | none |
| `pkg/bars` | Chart bar transforms (`ChartKind`, Heikin Ashi, Renko, timeframe resampling) | none |
| `pkg/chart-core` | Viewport transforms, TradingView-style price and time axes, multi-pane grid layout, drawings | none |
| `pkg/indicators` | Technical indicators and local Pine Script v6 subset lexer/parser/evaluator | none |
| `pkg/alert-core` | Alert evaluation rules and paper trading account/position engine | none |
| `pkg/tradingview` | Socket.IO framing, RPC protocol, subscription auth, symbol search v3, live WebSocket worker | `.Clock .Fs .Net .Process .Random .Scheduler` |
| `pkg/market` | Binance/Yahoo fallbacks and unified background `MarketHub` | `.Clock .Fs .Net .Process .Random .Scheduler` |
| `pkg/store` | Parameterized SQLite persistence (`bsqlite`) and macOS Keychain credential store (`ui.desktop`) | `.Clock .Db .Env .Fs .Stdio` |
| `app` | Native macOS Metal desktop application (`bloodview`) and CLI smoke test | full host + `ui` / `ui.app` / `ui.desktop` |

## Build & Test

BloodView targets Blood `0.0.22` on macOS Apple Silicon (Xcode Command Line Tools required). Set up the toolchain and run:

```sh
# Install Blood 0.0.22 (or point BLOOD at an existing v0.0.22 binary)
export BLOOD=/path/to/blood
export BLOOD_TOOLCHAIN=local
export BLOOD_PKG_CACHE="$PWD/.blood-cache"

# Lock deps, check, test, and lint the workspace
"$BLOOD" pkg lock
"$BLOOD" check
"$BLOOD" test
"$BLOOD" lint

# Build the native macOS arm64 binary (once the app wave is complete)
"$BLOOD" build bloodview.main -o target/bloodview

# Run a live TradingView connectivity smoke check
./target/bloodview --smoke-tv NASDAQ:AAPL
```

## License

Licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** (`LicenseRef-MITNC-1.0`). See [LICENSE.md](LICENSE.md).

---

Originally forked from and inspired by [DegenView](https://github.com/degenview/degenview).
