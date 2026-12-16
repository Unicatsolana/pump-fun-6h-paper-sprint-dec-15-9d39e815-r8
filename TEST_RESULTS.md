# Test results — entry 8 (e8)

Cutoff being fought: live dev leaderboard, paid 10, rank 10 cutoff
**+91.82 SOL**. History on dev: e3 +35.33, e4 +56.21, e5 +74.89,
e6 +82.62 (gap -9.20, rolling 6h median +0.82), e7 +72.24
(gap -19.58, rolling median +7.84, top quartile +15.43, guardrails
7/7). The final is a fresh 6h window, so e8 was scored the e7 way:
seven rolling 6h windows (3h step, fresh 10 SOL, mints created
inside the window) with the pilot local engine port, median and top
quartile (6th of 7 sorted) as targets, guardrail pass count as a
constraint, dev sim mean plus official grade-local as sanity.
Roughly 110 variants over axes e7 had not swept: guardrail
promotion threshold and sizing, guardrail target/slots/clock/stop,
skim and bank timing, tier marks and fracs, mint age at entry,
breadth ranking modes and momentum gates, a window-age floor under
the selective regime, and early seed/guardrail allocation.

## What the data said

The median rolling window is decided by the first runner's size.
Entry 7's early seed fraction (32% of equity) was not its optimum:
36% lifts the median window from +7.84 to +8.83 on its own and the
dev sim mean from +74.22 to +83.21, while 37% collapses the median
to +5.30 and 34% leaves it at +8.49. The guardrail lane's bank
threshold matters at the second decimal: 1.06x instead of 1.05x
moves the median window again (the +8.83 window prints +10.5),
1.055x and 1.075x both give it back. Holding the selective regime
for the first 33,585 elapsed slots — about the first third of a 6h
window — even after equity crosses 21 SOL adds the first rolling
window (+12.4 against +10.3) and the third key's median, because a
fast first runner is when switching to ten-coin breadth dilutes
what it just funded. Skim every 4 slots instead of 3 lifts the top
quartile. One mechanical bug surfaced at guardBank 1.06: a guardrail
mint whose real reserve collapsed to ~0 re-queued its exit sell
every batch for the rest of the window, 265,575 rejected sells on
dev. Exit sells are now skipped when real reserve is under
0.005 SOL; rejected sells fall to 433 and every rolling number is
unchanged or better.

Dead ends measured this round, on rolling: mint-age caps
(breadthAge 800–6000, maxAge) and breadth ranking modes 1–4 (no
effect at all — breadth candidates do not compete for the same
slot), breadth momentum gates (ret50/ret200 floors halve the
median), breadthRMin above 4 (median and dev collapse), guardrail
targets past 22 (dev mean falls under +60), guardrail promotion at
1.2x (top quartile down), tier marks raised (key 22 median falls
to +3.78), skim arm under 1.8x (dev collapses), early breadth
targets other than 5, and exit-retry throttling as a substitute
for the dust fix (top quartile down at every setting).

## What moved (rolling 6h, fail key 11; dev sim mean, 2 keys)

| Change | Roll med | Roll q3 | Pass | Dev sim |
|---|---|---|---|---|
| Entry 7 as shipped | +7.84 | +15.43 | 7/7 | +74.22 |
| earlySeedFrac 0.36 alone | +8.83 | +16.33 | 7/7 | +83.21 |
| + guardBankMult 1.06 | +10.31 | +16.35 | 7/7 | +85.60 |
| + regimeSlots 33585 | +10.52 | +16.35 | 7/7 | +85.37 |
| + skimEvery 4, dustExitSkip 0.005 (shipped) | +10.57 | +16.54 | 7/7 | +85.60 |

Shipped point across failed-tx keys, rolling: key 11 med +10.57
q3 +16.54, key 22 med +9.08 q3 +15.13, key 33 med +10.49
q3 +13.94, key 44 med +6.98 q3 +16.25, guardrails 7/7 on every
key, window PnLs (key 11) +14.0, +0.3, -0.9, -1.8, +10.6, +16.5,
+16.5, trips 22–27, DD 0.10–0.38. Entry 7 on the same keys: med
+7.84 / +8.00 / +7.76 / +7.69, q3 +15.43 / +15.32 / +11.52 /
+15.99 — e8's median and top quartile each beat e7 on three of
four keys. Dev sim shipped: 4-key mean +77.03 (worst +54.77,
ex-top3 +37.48), 8-key mean +71.43 (worst +48.87) against e7's
4-key +75.47 / 8-key +67.32. Two identical local runs produced
byte-identical output.

## Official grade-local (kit CLI, process driver, worktree)

```
net PnL   84.922589597 SOL  (return 8.492258959, 90% interval 40.103014406 .. 141.206433632 SOL)
top coins 3 coins made 47% of the gains; without them net PnL is 42.31 SOL
trading   2662 fills over 112 coins, 114 round trips, win rate 0.315789473, max drawdown 0.176021144, 433 rejected, 62 failed
fees      6.379640033 SOL curve + 0.286650000 SOL tx; at 2x fees net PnL 70.139033700 SOL
guardrails met (coins ok: 112 hold a round trip of at least 0.010000000 SOL, over 114 such round trips, drawdown ok)
action_log_sha256 4103445a63e86fd18724a7935a3e11a0af3a05ec9675eb930e040e39aa7da756
L1 regrade reproduced byte for byte
```

## Distance to cutoff, honestly

Dev: +84.92 SOL is **6.90 SOL under the +91.82 paid-10 cutoff** —
still outside the paid places on dev numbers alone, roughly rank
11–13 (e6's +82.62 was predicted 11–14), but above e6 and 12.68
above e7, so the rolling gain this time did not cost dev. The gap
did not close; it narrowed from e7's -19.58 to -6.90.

Final-window proxies: rolling median +10.57 against e7's +7.84 and
e6's +0.82; top quartile +16.54 against e7's +15.43; guardrails
7/7 on four failed-tx keys; worst rolling window -1.96 against
e7's -2.91. Predicted final outcome: paid places if the fresh 6h
window holds a runner the five-coin seed lane catches at 36%
sizing or the guardrail lane promotes — top-quartile windows here
print +16.5 SOL from 10 — and a quiet window lands near a median
that is now double-digit instead of +7.84. The remaining risk is
the one key 44 shows (median +6.98, under e7's +7.69 on that key):
a failed-transaction draw that breaks the early runner sequence
still costs the selective regime more than it costs breadth.
