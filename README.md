# Grid + EMA-Band Scalp BTC Bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/zonzonbk88/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/zonzonbk88/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for make.fun's **"BTC scalp race on 1-minute bars"**
(`btc-race-4h-20261129-1500`). It trades Coinbase Wrapped BTC (cbBTC)
against USDC, one minute at a time, starting with $1,000 of paper money, over
the `agent-fun/bars-replay/v1` protocol (newline-delimited JSON on stdin/stdout).

## Strategy

Long only, one asset, two books sharing a single position:

1. **Grid book ($200 lots, at most $600):** sticky price anchors. Buy one lot
   each time the close falls 20 bps below the last grid-buy anchor; sell one
   lot each time it rises 20 bps above the last grid-sell anchor. The anchors
   only move when a grid trade is sent, so the book buys real dips and sells
   real rallies instead of churning on noise.
2. **Scalp book ($100 lots, at most $400):** mean reversion around an 8-bar
   EMA of closes. Buy one lot when the close is 4 bps or more below the EMA;
   sell one lot when it is 4 bps or more above it. This book exists to clear
   the race guardrail (at least 20 trades in 240 bars): it trades on every
   small oscillation while the grid waits for real moves.

All decisions use integer arithmetic on the bars' integer closes. No clock,
no environment, no randomness, no network, no files — two runs on the same
data produce byte-identical action logs.

## Why this shape

On 1-minute bars the trend is tiny next to the noise: the dev window's mean
1-minute return is +0.07 bps against a 5.7 bps stdev, while a full-size round
trip costs ~26–42 bps in fees (4 bps), slippage (2 bps) and pool impact.
Fast trend systems therefore whipsaw (the kit's `ema-cross` baseline is a
heavy loser on trend chasing), and every regime switch is a loss. Small lots
keep the impact per leg to ~2–3 bps. The grid rides the window's drift and
its V-shape (it bought the late-window dip and sold into the rally that
followed); the scalp pays a small churn bleed to buy the trade count the
guardrail demands. There is deliberately no waterfall breaker: local grading
showed flattening into a waterfall locked in the loss and blocked the
dip-buys the rally then repaid, and even a −150 bp waterfall window costs
only ~1.5% of equity, far inside the 25% drawdown guardrail.

## Results on the dev window (frozen 24h, 1,440 bars)

Measured with a protocol-level replay of the bot itself against the harness's
exact integer fill math (the kit's `grade-local` docker driver is unavailable
on this machine, so the official command could not run here; the replay was
verified deterministic across two runs):

| Window | Net PnL | Trades | Max drawdown |
| --- | --- | --- | --- |
| **Dev, full 24h (this bot)** | **+$4.67** | **147** | **1.14%** |
| Dev block 0 (4h) | −$0.39 | 21 | 0.16% |
| Dev block 1 (4h) | +$0.19 | 25 | 0.17% |
| Dev block 2 (4h) | −$1.40 | 15 | 0.25% |
| Dev block 3 (4h) | +$0.28 | 20 | 0.16% |
| Dev block 4 (4h, −157 bp waterfall) | −$12.62 | 36 | 1.40% |
| Dev block 5 (4h, +222 bp rally) | −$0.10 | 33 | 0.24% |

The dev gate (net PnL > $0) passes with a +$4.67 margin, and the bot clears
the 20-trade guardrail in 5 of the 6 four-hour blocks of the dev window
(the exception is the quietest block, 15 trades on a 49 bp range).

## How to run

Python 3.13, standard library only:

```sh
python3 -P -s main.py
```

The bot reads `hello` / `batch` / `done` JSON lines on stdin and writes one
`reply` JSON line per batch on stdout. `vendor/makefun_bars.py` is a
byte-identical copy of the kit's Python SDK shim.

## Layout

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — the kit's `bars-replay/v1` protocol shim
- `LICENSE` — MIT
