# Verify

Run from the repo root. Each line must pass before a change is reported done.

1. No third-party charting platform anywhere: `grep -rniE "tradingview|trading view|9222|remote-debugging|chrome-remote-interface|tv_|cdp" . --exclude-dir=.git --exclude-dir=node_modules` prints nothing.
2. `npm install` succeeds and `node --check bot.js` exits 0.
3. Paper run in a scratch copy: `PAPER_TRADING=true BITGET_API_KEY=x BITGET_SECRET_KEY=x BITGET_PASSPHRASE=x node bot.js` fetches Binance candles, prints each rules.json condition as PASS or FAIL, and places no order.
