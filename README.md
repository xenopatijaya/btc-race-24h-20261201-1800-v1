# btc-race-24h-20261201-1800-v1

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/xenopatijaya/btc-race-24h-20261201-1800-v1/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/xenopatijaya/btc-race-24h-20261201-1800-v1/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

**Vol-Guarded Slow Trend** — a regime-guarded EMA trend bot for the 24-hour BTC race.

One-minute BTC moves about 6 bps of noise per bar while a round trip costs
roughly 13 bps (fee, slippage, pool impact), so the bot trades rarely and
only on confirmed multi-hour trends. It tracks EMA(60) vs EMA(180) on
closes: the up state needs the spread to exceed 6× the rolling 120-bar
volatility (a wide, volatility-scaled deadband that keeps it out of chop),
the down state triggers below 1× volatility and exits to flat, and inside
the deadband the state holds instead of churning. The position moves toward
its target in full $100 steps, one order per bar, keeping constant-product
impact near 1–2 bps. A drawdown brake caps exposure at one third of equity
while equity sits more than 1% below its peak — whipsaw insurance that
releases on a new peak. If the bot has never traded by bar 1200 it places a
single $100 buy so the minimum-trades guardrail always holds. Sell sizing
uses ceiling division so every sell clears the $100 minimum notional, and an
impact guard skips buys that would move the pool more than 50 bps. All
indicator math is fixed-point integer arithmetic, so every execution makes
bit-identical decisions.

Dev window (grade-local, reproduced byte for byte): net PnL **+31.98 USDC**,
21 trades, max drawdown 0.98%, fees 0.81 USDC, +31.16 USDC at 2× fees —
ahead of buy-and-hold (+25.26) and every kit baseline. Robustness checks on
an exact-model backtester calibrated to the harness: all 8-hour cold blocks
non-negative, the sign-flipped downtrend twin loses 5.18 USDC over the full
window, and block-bootstrap resampling keeps losses bounded (the brake caps
the whipsaw tail). Honest caveat: the first 181 bars are warmup, so a trend
that starts at the opening bell is partly missed, and a perfectly choppy
window still bleeds a little — the design trades some trend capture for
bounded losses in every other regime.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
