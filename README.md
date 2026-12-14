# BTC 5-minute live predictor

A single-page live dashboard for Polymarket US "BTC Up or Down 5m" markets.

- Live BRTI price (the index these markets settle on) and Up/Down prices, price to beat and fee from the public Polymarket US gateway
- Overall call for each window, with price vs target, trend, Polymarket crowd and news as supporting signals
- Predictions locked 30 seconds in and at halfway, scored when each window settles
- Payout calculator with "lock in" tracking of estimated wins and losses

Open `index.html` in a browser, or serve it with GitHub Pages. Everything runs in the browser; there is no server and no account login.

This is a research tool, not financial advice. In backtests the market's own price was the most accurate predictor; expect "skip" most of the time.
