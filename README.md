# solana-hourly-bars-dec19

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/mkini5700-lang/solana-hourly-bars-dec19/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/mkini5700-lang/solana-hourly-bars-dec19/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

Capitulation-reversal core with a breadth-confirmed trend sleeve for the
free Solana hourly bars sprint (72 hours, seven symbols, 10,000 USDC paper
capital, long only). Cash is the default: a symbol down at least 5% over
12 hours that then closes above the previous bar's high is bought at 24%
of equity (up to three at once) with an ATR target, a stop at the tighter
of 2.5 ATR and -5%, and a 24-bar time stop. When at least five of seven
symbols are up over 12 hours and the median is up more than 0.5%, the two
strongest volatility-adjusted names are held at 24% each until breadth
breaks or a 3.5% trailing stop trips. A paced $75 probe keeps filled
trades comfortably above the 8-trade guardrail. See STRATEGY.md for the
design and BACKTEST.md for rolling-window results versus buy-and-hold.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yjkvqd23&utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
