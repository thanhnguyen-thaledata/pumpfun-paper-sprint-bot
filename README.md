# Pump.fun 6H Paper Sprint — Dip-and-Turn Reversal Bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/thanhnguyen-thaledata/pumpfun-paper-sprint-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/thanhnguyen-thaledata/pumpfun-paper-sprint-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

Entry for the make.fun bounty [Pump.fun 6H Paper Sprint: Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e): a paper-trading bot for the `agent-fun/replay/v2` harness, replayed over 6 hours of recorded pump.fun data and ranked by net PnL.

## Strategy

Fast strength in this market is faded by the recorded flow, so the bot never chases a rise. It waits for a coin that has already proven demand (its real SOL reserve once reached several SOL) to flush well below its peak price, stabilize, and turn — the price has bounced off its window low and the last ~40 slots of flow are decisively buy-heavy — and only then buys, in three tiers:

- **Tier A (core):** deepest flushes (≥32% off peak) on the strongest coins (real reserve still ≥ 10 SOL), 0.30 SOL stake.
- **Tier B (breadth):** slightly shallower flushes on strong coins, 0.03 SOL stake.
- **Tier C (insurance):** the first pullback of a young proven coin at the 0.01 SOL guardrail minimum, hard-capped at 16 buys per run, so a sparse final window still clears the 20-coin round-trip guardrail.

Exits are quick scalps shared by all tiers: a +12% take-profit, a −10% stop, a trailing stop once a position has run, and a 360-slot time stop, recycling the five position slots. A coin whose position has fully closed is never re-entered. Every decision is a pure function of the batches seen so far — no clock, no environment, no unseeded randomness — so the two graded executions agree byte for byte.

On the kit's 24-hour dev window the bot grades **+0.098 SOL** net PnL with 63 round trips over 63 distinct coins and a max drawdown of 1.2%.

## Run

The grader runs the bot as:

```
python3 -P -s main.py
```

It speaks the replay wire protocol (JSON lines on stdin/stdout) through the kit's Python SDK, vendored at `vendor/makefun_bot.py`. `main.py` holds the whole strategy.

## License

MIT — see `LICENSE`.
