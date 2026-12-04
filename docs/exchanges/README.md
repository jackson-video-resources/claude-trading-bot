# API Key Setup Guides

Neutral, step-by-step references for creating an API key. They are listed alphabetically and no exchange is recommended. Use the one for your own exchange. If your exchange isn't here, any exchange the `ccxt` library supports for spot works: follow the same rules below and look up your exchange's own help pages.

**Rules that apply to every exchange:**
- **Spot trading permission: ON**
- **Withdrawals: OFF**: your bot never needs this permission
- **IP whitelist: ON** if you know your IP, so your key only works from your machine

Guides:

- [Binance](binance.md)
- [Bitfinex](bitfinex.md)
- [BitGet](bitget.md)
- [Bybit](bybit.md)
- [Coinbase Advanced](coinbase.md)
- [Gate.io](gateio.md)
- [Kraken](kraken.md)
- [KuCoin](kucoin.md)
- [MEXC](mexc.md)
- [OKX](okx.md)

Once you have your key, secret and passphrase (not every exchange uses a passphrase, so check your guide), paste them into your `.env` file along with your exchange's `ccxt` id:

```
EXCHANGE=your_exchange_id
API_KEY=your_key_here
API_SECRET=your_secret_here
API_PASSPHRASE=your_passphrase_here
```

The bot trades spot only.
