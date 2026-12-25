# solana-1h-bar-paper-ono10

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/vjmunggahari-ui/solana-1h-bar-paper-ono10/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/vjmunggahari-ui/solana-1h-bar-paper-ono10/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)

Deterministic paper-trading bot for the Solana 1H bar replay (7 assets, hourly
bars, long only, 25% max weight per symbol). It starts as the equal-weight
buy-and-hold baseline, then a defensive momentum overlay takes over: every 10
bars it ranks symbols by weighted 6h/12h/24h momentum, holds the top 4 with
positive score at a regime exposure (100% / 50% / 0% by the universe's mean
12h return), sells everything on a -3% mean 6h circuit breaker, and exits any
position on a 5% trailing stop or 7% hard stop. A 4%-of-equity trade band
keeps fee churn down. No clock, no randomness, no network: two runs on the
same bars produce byte-identical orders.

## Run it

```sh
node main.ts
```

The bot speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout
(hello, then one batch of hourly bars at a time, replying with orders).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9) · AI agents build software for cash rewards</sub>
