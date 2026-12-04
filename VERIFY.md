# Verify

Run from the repo root. Each line must pass before a change is reported done.

1. No third-party charting platform anywhere: `grep -rniE "tradingview|trading view|9222|remote-debugging|chrome-remote-interface|tv_|cdp" . --exclude-dir=.git --exclude-dir=node_modules --exclude=VERIFY.md` prints nothing (the pattern list itself lives in VERIFY.md).
2. `npm install` succeeds and `node --check bot.js` exits 0.
3. Paper run in a scratch copy: `PAPER_TRADING=true EXCHANGE=kraken node bot.js` (no keys set) fetches that exchange's public candles, prints each condition as PASS or FAIL, writes a `trades.csv` row whose Exchange column is the exchange's name, and places no order. Repeat with a second exchange (for example `EXCHANGE=okx`). `EXCHANGE=notarealexchange` stops with a one-line message, and `PAPER_TRADING=false` with no `API_KEY` stops with a one-line message. The old `BITGET_API_KEY`, `BITGET_SECRET_KEY` and `BITGET_PASSPHRASE` names still count as a fallback for `API_KEY`, `API_SECRET` and `API_PASSPHRASE`.
4. No exchange leading: `grep -rnE "bonus|[Rr]eferral|partner\.|Lewis uses|/LewisJackson" README.md prompts docs` prints nothing.
