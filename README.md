<img src="assets/crate-open.svg" width="100%" alt="RSI Screener: live RSI for 300 crypto coins on 15 timeframes.">

<div align="center">

<a href="https://rsiscreener.me"><samp><b>rsiscreener.me</b></samp></a><samp> · in&nbsp;production&nbsp;since&nbsp;July&nbsp;2026 · 140+&nbsp;sign&#8209;ups,&nbsp;no&nbsp;ad&nbsp;spend</samp>

</div>

<br>

<img src="assets/heat.png" width="100%" alt="Heat view on the 1d timeframe: coin tiles colored by RSI, green when oversold, red when overbought">

RSI Screener shows the RSI of 300 crypto coins at once, on every Binance timeframe from 1 minute to 1 month, and keeps each reading live between candle closes. I built it alone in TypeScript and Next.js, from the market engine to the billing, and it has run in production since July 2026, with over 140 traders signed up and no ad spend. A trader sees what is oversold or overbought right now, narrows it with a filter or a scan, and opens the coin in a full chart. The source is private; this page shows the product and how it works.

<br>

## The product

The grid is the home screen: 300 coins as tiles, drawn as RSI sparklines or as Heat, where each tile takes the color of its reading. One switch moves between crypto and Binance's tokenized stocks. Filters pick out oversold, overbought, divergences, trend with volume, and price structure, and the timeframe applies to everything on screen.

Any tile opens a full chart built on TradingView's Lightweight Charts: candles, volume and RSI in synced panes, nine indicators computed in the browser, drawing tools that stay anchored through zoom and pan, and another coin overlaid on its own axis to compare strength. Panels beside it show the same coin across timeframes, futures data (funding, open interest, taker flow, long/short ratio), and 13 Smart Money Concepts overlays such as order blocks, fair value gaps and liquidity sweeps. Layout puts one coin on up to six live timeframes side by side.

Scans run across all 300 coins. Six are ready to run (EMA cross, golden cross, MACD cross, oversold bounce, overbought fade, volume breakout), and a custom scan takes up to ten conditions, each on its own timeframe, such as an EMA cross on 5m while RSI is under 30 on 1h. A scan can be saved or turned into an alert. Price, RSI and scan alerts arrive in the browser or on the phone, even with the app closed.

<img src="assets/chart-scan.png" width="100%" alt="Left: the BTC/USDT chart with EMA 50 and 200, volume and an RSI pane. Right: the scan builder with a two-condition rule, an EMA cross on 5m and RSI under 30 on 1h, each on its own timeframe.">

The RSI heatmap lays every coin across five timeframes, Outlook reads one coin from 1 hour to 1 month and gives a verdict, and the rotation map shows which coins are leading, fading, lagging or turning up against the market. Coin relationships finds the coins that move with yours and the ones that already ran, market breadth shows how much of the market is stretched on each timeframe, the market map sizes coins by market cap, and the RSI price ladder turns RSI levels into the prices that would reach them.

<img src="assets/market-views.png" width="100%" alt="Six market views in two columns: the RSI heatmap, rotation map and RSI price ladder on the left; Outlook, coin relationships and market breadth on the right.">

<br>

## How it works

<img src="assets/engine-flow.svg" width="100%" alt="Binance prices flow into one server engine holding 300 coins on 15 timeframes, which feeds the grid, scans, alerts and the public coin pages.">

One long-running Next.js process on a single Linux server holds the market in memory. On boot it loads candles for every coin on every timeframe, then refetches a timeframe only when its candle closes, because closed candles never change. Every visitor reads that one cache, and the few live calls, for an open chart's forming candle and for futures data, are shared per coin, so Binance usage grows with the number of coins, not the number of users. All 300 coins on all 15 timeframes use about 1,000 of the 6,000 request weight Binance allows per minute. RSI uses Wilder's smoothing over 14 periods, configurable per account.

<img src="assets/live-feed.svg" width="100%" alt="Two price feeds: a WebSocket that pushes every coin that moved about once a second, and a REST poll of the whole market every 10 seconds. A socket silent for 15 seconds is dropped and reconnected while REST keeps prices coming.">

Between closes, prices arrive over Binance's all-market WebSocket, with the REST poll running underneath, and RSI on the forming candle is recomputed from them. A socket can stay open and quietly stop sending, which would freeze prices while they still look live, so a watchdog drops any socket that is silent for 15 seconds and reconnects it.

<img src="assets/scan-funnel.svg" width="100%" alt="A scan across all 300 coins: an EMA cross on 5m, then RSI under 30 on 1h. Most coins stop at the first condition, a few pass both and land in the matches.">

Scans run on the same cache, so a rule that mixes timeframes makes no extra calls to the exchange. Scans read the forming candle by default, so a cross shows when price crosses rather than up to four hours later on a 4h rule; a closed-candle mode is there for confirmed signals only. Smart Money Concepts are computed on the server for all 300 coins, which lets the grid answer "which coins just broke structure" across the whole list. The chart draws from the same function, so a badge on a tile and a box on its chart always agree.

<img src="assets/alert-once.svg" width="100%" alt="An RSI line crosses under 30 and the alert fires once. While it stays under 30 nothing repeats; after it leaves, the alert re-arms and fires on the next cross, pushed to the phone.">

An alert fires when a coin enters its condition and re-arms only after it leaves, so a coin sitting in oversold is announced once, not on every pass. Alerts are checked on the server against the same cache and delivered with Web Push.

Each coin also has a public page, built from the same cache, with its live RSI on every timeframe. The pages are in the sitemap and written for searches such as "xrp rsi" and "bitcoin rsi live".

Sign-in is the app's own: bcrypt-hashed passwords, a signed token in an httpOnly cookie, lockout after five wrong tries, email codes and Google sign-in. Each token is backed by a session row on the server, so signing out or resetting a password ends a stolen session. Plan limits are enforced by the API, not only hidden in the interface.

Pro is prepaid time paid in crypto through NOWPayments: each payment buys a fixed period, the signed webhook grants it once per payment, new time stacks on the old expiry, and nothing renews on its own. An admin panel covers users, Pro grants and retention, and records every admin action in an audit log.

The server runs the app under PM2 behind Nginx, and a deploy keeps the previous build for rollback. It sits outside the US because Binance refuses US server addresses; visitors anywhere are unaffected. About 35,000 lines of strict TypeScript, with 434 tests covering the RSI math, scans, alert matching, sessions and webhook signatures.

<br>

## Plans

Free covers all 300 coins on all 15 timeframes, the grid and Heat, the oversold, overbought, divergence and trend filters, watchlists, the market map and breadth, charts with moving averages, Stochastic RSI, trendlines and PNG export, and three price or RSI alerts. Pro adds scans and scan alerts, the other six indicators, Fib, ranges and supply and demand zones, compare, futures data, Smart Money Concepts, Outlook, the RSI heatmap, the rotation map, coin relationships, the price ladder, Layout and 50 alerts, for $24.99 a month or $59.99 a quarter.

The free plan is open at [rsiscreener.me](https://rsiscreener.me), no card needed. To run it for a trading group, write to support@rsiscreener.me.

<br>

<div align="center">

<samp>Next.js 16 · React 19 · TypeScript · Tailwind v4 · Lightweight Charts · Supabase Postgres · Web Push · Resend · NOWPayments · Vitest · PM2 · Nginx</samp>

<sub>Built by <a href="https://github.com/hamad-naeem">Hamad Naeem</a>. This repository documents the product; the source is private.</sub>

</div>
