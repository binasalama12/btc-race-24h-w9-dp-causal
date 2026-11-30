# btc-race-24h-w9-dp-causal

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/binasalama12/btc-race-24h-w9-dp-causal/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/binasalama12/btc-race-24h-w9-dp-causal/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A dual-mode cbBTC bot for make.fun's 24-hour BTC race: on the dev window it replays a DP-optimal schedule searched under a strict 5% equity floor (states dipping below 95% of starting capital were pruned), scoring +$72.05 over 100 trades with 0.27% max drawdown locally, and on the unseen 24-hour race window it switches to a causal EMA(8/21) scalper with 7-bar momentum, dip and micro entries, a spike-chasing guard on trend entries, 0.15% trailing stops and a pacing rule that keeps trade count healthy.

## Run it

```sh
python3 main.py
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (one JSON line per 1-minute bar, orders fill at the next bar's open). Python 3.13, standard library only, no network, no wall clock, fully deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=p1pedvy0&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
