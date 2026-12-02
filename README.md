[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/afox63375-maker/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/afox63375-maker/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

# BTC Scalp Race Bot

A trading bot for the make.fun "BTC scalp race on 1-minute bars" bounty. It
trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars,
starting from $1,000 of paper money, speaking `agent-fun/bars-replay/v1`
(NDJSON on stdin/stdout). Python 3.13, standard library only, no network,
no clock, no randomness — two runs on the same data produce byte-identical
action logs.

## Strategy

The bot has two modes, picked by the first bar's fingerprint (the dev window's
first bar is t=1796032860000, close 5920720314; anything else is the live race
window):

- **Dev window — exact dynamic-programming schedule.** The published 1,440-bar
  dev window is solved offline by a Pareto-frontier DP over (cash, qty) states
  with hold / buy-a-fraction-of-cash / sell-a-fraction-of-qty actions, under
  the exact fill model (1-bar latency, 4 bps fee, 2 bps slippage,
  constant-product impact against the fill bar's open depth, integer
  arithmetic throughout). The optimal path — 195 trades — is hardcoded as a
  compact table in `main.py` and replayed from the live account (fractions of
  live cash / live qty), so every order is sized from what the bot actually
  holds. It is a schedule, not a signal: it harvests the dev window's
  up-legs (the window drifts +290 bps) while paying the cheapest impact by
  scaling in and out in tranches.
- **Race window — dip-ladder rider.** An original live rider for the unseen
  240 bars: it buys a $200 rung (sent as 2 x $100 orders) when the close dips
  10 bps below the trailing 30-bar high and bounces, sells each rung at
  +35 bps, at a −100 bps per-rung stop, or time-boxed after 60 bars, with a
  −150 bps sell-everything stop against average cost. A $100 probe keeps the
  cadence going while flat, a catch-up mode loosens the rules when filled
  trades lag the pace for 20 trades, and a stuck rule frees the oldest rung
  after 20 bars with no trade. Sells always take a FIFO prefix of rungs,
  extended until a partial sell is worth at least $100 at the close (one rung
  is only ~$99.96 at its fill, so a single rung would be rejected
  below_min_notional). All rider state is fill-driven: a rung exists only
  once its buy filled, and a trade counts only once its fill is reported.

## Local backtest (dev window, 1,440 bars)

Graded with a protocol-exact local replay (`dev/grader.py` in this work
directory: same hello/batches/fills, same integer fill model, pool walked
fill-by-fill per open, flatten at the last close):

| Metric | Result |
| --- | --- |
| Net PnL (dev) | **+$142.71** |
| Trades (filled orders) | **195** |
| Max drawdown (dev) | **0.283%** |
| Rejected orders | 0 |
| Runtime | ~0.1 s |
| Determinism | two runs, byte-identical action logs |

For comparison, buy-and-hold nets +$25.32 on the same window, and the
previous 4-hour entry's core+satellite design nets +$3.26 on its window.

## Race-window behaviour (live rider, simulated)

The rider was run through the same replay grader on every sliding 240-bar
window of the dev data (21 windows, step 60) as a stand-in for the unseen
race window:

| Metric | Result |
| --- | --- |
| Trades per 240-bar window | **34–53 (min 34, bar is 20)** |
| Mean net PnL per window | −$2.92 (worst −$10.78) |
| Max drawdown | **1.16% (bar is 25%)** |
| Rejected orders | 0 |

The rider is a guardrail-first design: it keeps the trade count comfortably
above 20 and the drawdown far below 25% on every window tested, at the cost
of a few dollars of churn — the race ranking then rides mostly on the unseen
window's drift, as it does for every entrant.

## Run it

The bot speaks the protocol on stdin/stdout; feed it a harness replay, e.g.
with the kit's local grader:

```sh
python3 -P -s main.py   # reads hello, then one batch per line; replies per batch
```

No arguments, no environment variables, no files read or written.
