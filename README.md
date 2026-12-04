# Claude Trading Bot

An automated trading bot you set up by talking to Claude Code. It pulls live candles from your exchange, checks your strategy, and only trades when every condition passes. You choose your exchange: any spot exchange the `ccxt` library supports.

[![Watch the video](https://img.youtube.com/vi/aDWJ6lLemJU/maxresdefault.jpg)](https://www.youtube.com/watch?v=aDWJ6lLemJU)

> **December 2026:** this replaces an older repo of mine. It uses your exchange's market data only, for both the strategy check and the trade.

---

## What This Does

**Five things you get from this setup:**

1. **Claude connected to your exchange** — reads live candles from your exchange and places trades on it automatically
2. **A safety check** — every condition in your strategy must pass before a single trade goes through
3. **24/7 cloud execution** — deploy to a Hostinger VPS and it runs on a schedule, even when your laptop is closed
4. **Automatic tax accounting** — every trade logged to `trades.csv` with date, price, fees, and net amount, ready for your accountant
5. **Free** — no email, no course, no upsell. Everything is in this repo.

---

## The One-Shot Prompt

> **This is the thing you paste.** Open Claude Code in this directory, paste the entire contents of [`prompts/02-one-shot-trade.md`](prompts/02-one-shot-trade.md), and Claude will do the rest.

Here's what it does when you run it:

| Step | What Claude does |
|------|-----------------|
| 1 | Reads your `rules.json` strategy |
| 2 | Pulls live candles from your exchange's free public market data |
| 3 | Calculates MACD from raw candle data |
| 4 | Evaluates market bias (bullish / bearish / neutral) |
| 4b | Checks trade limits — daily cap and max trade size |
| 5 | Runs the safety check — every entry condition checked |
| 6 | Places a spot market buy on your exchange if all conditions pass |
| 7 | Logs the trade to `trades.csv` — date, price, fees, net amount (tax-ready) |
| 8 | Saves full decision log to `safety-check-log.json` |

If anything fails the safety check, it stops and tells you exactly which condition failed and the actual values. No trade goes through unless everything lines up.

---

## Getting Started

### Step 1 — Paste the one-shot prompt into Claude Code

Copy the entire contents of [`prompts/02-one-shot-trade.md`](prompts/02-one-shot-trade.md) and paste it into your Claude Code terminal.

That's it. Claude acts as your onboarding agent — it clones the repo, asks which exchange you use, walks you through connecting it, sets your trading preferences, optionally builds a strategy from a YouTube channel, deploys it to a Hostinger VPS, and runs the bot for the first time. Every step is interactive. It pauses when it needs something from you and handles everything else automatically.

---

## What's Happening Under the Hood

For anyone who wants to understand the steps manually, or troubleshoot a specific part:

### Prerequisites

- **Claude Code** installed and running
- **An account on a spot exchange of your choice**, only needed for live trading. Practice (paper) mode needs no account or keys
- **Node.js 18+** — check with `node --version`

---

### Clone the repo

**Mac / Linux:**
```bash
git clone https://github.com/jackson-video-resources/claude-trading-bot
cd claude-trading-bot
```

**Windows:**
```powershell
git clone https://github.com/jackson-video-resources/claude-trading-bot
cd claude-trading-bot
```

---

### Set your exchange and API credentials

**Mac / Linux:**
```bash
cp .env.example .env
```

**Windows:**
```powershell
Copy-Item .env.example .env
```

Open `.env` and fill in. `EXCHANGE` is your exchange's `ccxt` id (lowercase, for example `kraken`, `okx` or `coinbase`). Keys are only needed when you turn paper trading off. The old `BITGET_*` key names still work as a fallback.

```
EXCHANGE=your_exchange_id
API_KEY=your_api_key_here
API_SECRET=your_api_secret_here
API_PASSPHRASE=
PAPER_TRADING=true
PORTFOLIO_VALUE_USD=1000
MAX_TRADE_SIZE_USD=100
MAX_TRADES_PER_DAY=3
```

**Getting your API key:**

Per-exchange reference guides are in [docs/exchanges](docs/exchanges/README.md), listed alphabetically: Binance, Bitfinex, BitGet, Bybit, Coinbase Advanced, Gate.io, Kraken, KuCoin, MEXC, OKX. If your exchange isn't listed, its own help pages cover API keys.

Rules that apply to every exchange: **spot trading permission ON, withdrawals OFF, IP whitelist ON** if you know your IP.

---

### Run the bot manually

```bash
node bot.js
```

---

## Deploy to a Hostinger VPS (Run in the Cloud 24/7)

The local setup runs when your laptop is open. A Hostinger VPS lets the bot check for setups around the clock — even while you sleep.

> **Note:** The cloud runs exactly the same code as your laptop: your exchange's public market data for candles, and your exchange for orders.

### 1. Get a VPS

Grab a Hostinger VPS — the cheapest KVM plan is plenty, from ~$5/mo: **https://hostinger.com/lewisjackson10**

Once it's provisioned, Hostinger gives you an IP and root password. SSH in:

```bash
ssh root@YOUR_VPS_IP
```

### 2. Deploy

On the VPS:

```bash
apt update && apt install -y nodejs npm git
git clone <your-repo-url> bot && cd bot
npm install
```

### 3. Set your environment variables

Create a `.env` file on the VPS with everything from `.env.example`:

| Variable | Example |
|----------|---------|
| `EXCHANGE` | your exchange's ccxt id |
| `API_KEY` | your key |
| `API_SECRET` | your secret |
| `API_PASSPHRASE` | your passphrase, if your exchange uses one |
| `PORTFOLIO_VALUE_USD` | 1000 |
| `MAX_TRADE_SIZE_USD` | 100 |
| `MAX_TRADES_PER_DAY` | 3 |
| `PAPER_TRADING` | true (set to false when ready) |
| `SYMBOL` | BTCUSDT |
| `TIMEFRAME` | 4H |

### 4. Set a cron schedule

The bot runs one check and exits, so schedule it with the VPS's built-in cron. Run `crontab -e` and add one line matching your chart timeframe (all run from the repo dir and log to `bot.log`):

| Timeframe | Crontab line | What it means |
|-----------|----------|----------------|
| 4H chart | `0 */4 * * * cd /root/bot && /usr/bin/node bot.js >> bot.log 2>&1` | Every 4 hours |
| 1D chart | `0 9 * * * cd /root/bot && /usr/bin/node bot.js >> bot.log 2>&1` | Once a day at 9am UTC |
| 1H chart | `0 * * * * cd /root/bot && /usr/bin/node bot.js >> bot.log 2>&1` | Every hour |

### 5. Start in paper trading mode

`PAPER_TRADING=true` logs every decision but never places real orders. Watch a few days of paper trades, confirm the logic matches what you expect, then flip it to `false`.

---

## Build Your Own Strategy (Optional)

The example `rules.json` uses the van de Poppe + Tone Vays BTC strategy. To build one from any trader's public videos:

1. Go to [Apify](https://apify.com?fpr=3ly3yd) and search the actor store for **YouTube Transcript Scraper** — takes about 30 seconds per channel
2. Paste the output into `prompts/01-extract-strategy.md`
3. Run that prompt in Claude Code — it generates a `rules.json` tailored to that trader's methodology

---

## Files

| File | What it does |
|------|-------------|
| `rules.json` | Your strategy — indicators, entry rules, risk rules |
| `.env` | Your exchange and credentials (gitignored — never commits) |
| `prompts/01-extract-strategy.md` | Build rules.json from trader transcripts |
| `prompts/02-one-shot-trade.md` | **The one-shot prompt — paste this to trade** |
| `safety-check-log.json` | Auto-generated log of every trade decision |
| `trades.csv` | Tax-ready trade record — auto-written on every execution |

---

## Tax Accounting

Every trade the bot places is automatically written to `trades.csv` with the columns your accountant needs:

| Column | Description |
|--------|-------------|
| Date | ISO date of the trade |
| Time | UTC time |
| Exchange | Your exchange's name |
| Symbol | e.g. BTCUSDT |
| Side | Buy / Sell |
| Quantity | Units traded |
| Price | Price per unit at execution |
| Total USD | Gross trade value |
| Fee (est.) | Estimated exchange fee |
| Net Amount | Total USD minus fee |
| Order ID | Exchange reference |
| Mode | Paper / Live |

At tax time: open the file, hand it to your accountant, or import it directly into your accounting software. Nothing to reconstruct.

For a quick summary of your trading activity, run:

```bash
node bot.js --tax-summary
```

This prints total trades, volume, and fees paid.

---

## Safety

The safety check conditions are written in `bot.js` (VWAP, EMA(8), RSI(3) and a 1.5% distance from VWAP). `rules.json` names the strategy and documents it; changing it alone does not change the checks, so a different strategy means editing `bot.js` too.

Every condition in your `entry_rules` must pass before a trade goes through. One fails — nothing happens. The bot tells you exactly which condition failed and the actual value it saw.

Additional guardrails that apply regardless of strategy:
- Maximum trade size capped at `MAX_TRADE_SIZE_USD` in `.env`
- Maximum trades per day capped at `MAX_TRADES_PER_DAY` in `.env`
- Spot only: the bot only ever buys, and a bearish setup is blocked
- Position sizing calculated from your portfolio value — max 1% risk per trade
- Every decision logged to `safety-check-log.json` with exact indicator values
- Every executed trade recorded in `trades.csv` for accounting

This repo isn't affiliated with any charting platform or exchange.

**This is not financial advice.** Build your strategy properly. Run the backtest. Paper trade before going live. Never put in more than you can afford to lose.

---

## Resources

- [Apify](https://apify.com?fpr=3ly3yd) — search actor store for "YouTube Transcript Scraper"
