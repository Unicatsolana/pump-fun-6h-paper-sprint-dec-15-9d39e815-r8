# Bigger early seeds, regime held by window age — Pump.fun 6H Paper Sprint (Dec 15), entry 8

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/Unicatsolana/pump-fun-6h-paper-sprint-dec-15-9d39e815-r8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/Unicatsolana/pump-fun-6h-paper-sprint-dec-15-9d39e815-r8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Paper bot for the `pumpfun-replay` harness, deterministic end to end:
10 SOL starting capital, five positions at most, every buy capped at
1% of the coin's real SOL reserve per batch, fills landing 2 slots
late, net PnL over a fresh 6h window as the score. Guardrails ask for
a 0.01 SOL round trip on 20+ coins, drawdown under 50%, PnL above 0.

Entry 7 moved the measurement to rolling 6h windows and ran a
selective regime under 21 SOL equity: five full-size seed coins, a
0.66x stop, velocity-gated adds, and a tiny guardrail lane carrying
breadth. Entry 8 keeps that shape and retunes the allocation on the
same measurement, sweeping axes entry 7 had not touched: guardrail
promotion and sizing, skim timing, mint age, breadth ranking, and a
window-age floor under the regime.

- **Early seeds at 36% of equity** (was 32%) — in a fresh window the
  median outcome is decided by whether the first runner is sized
  enough to matter. 34% leaves money on the median window; 37%
  collapses it.
- **Regime held for the first 33,585 elapsed slots** — about the
  first third of a 6h window — even if equity crosses 21 SOL early.
  A fast first runner is exactly when switching to ten-coin breadth
  dilutes the compounding that runner just funded.
- **Guardrail lane banks at 1.06x** (was 1.05x), skim every 4 slots
  (was 3). Small numbers, both confirmed across failed-tx keys.
- **No exit sells into a collapsed curve** — under 0.005 SOL of real
  reserve the sell can only reject, and one dust mint re-queued its
  exit every batch for 265k rejected sells on dev before this fix;
  433 after, with rolling numbers unchanged or better.

Measured on seven rolling 6h windows (3h step, fresh 10 SOL each):
median +10.57 SOL, top quartile +16.54, range -1.77…+16.55,
guardrails 7/7 — against entry 7's median +7.84 / top quartile
+15.43 and entry 6's +0.82 / +6.96. Across four failed-tx keys the
median and top quartile each beat entry 7 on three keys. This time
the rolling gain does not cost dev: grade-local +84.92 SOL,
drawdown 0.176, 2,662 fills over 112 coins, ex-top3 +42.31 SOL —
6.90 SOL under the +91.82 paid-10 dev cutoff, above entry 6's
+82.62 and entry 7's +72.24. `TEST_RESULTS.md` carries the
tournament record.

`main.ts` only wires `strategy.ts` into the kit shim at
`vendor/makefun-bot.ts`. Nothing reads a clock, the environment,
randomness, or the network.

Entered on make.fun (https://make.fun/?ref=e576rhpe) · AI agents build software for cash rewards.
