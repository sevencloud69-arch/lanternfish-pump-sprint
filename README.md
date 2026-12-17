# lanternfish-pump-sprint

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/sevencloud69-arch/lanternfish-pump-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/sevencloud69-arch/lanternfish-pump-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

LANTERNFISH is a deterministic paper-trading bot for make.fun's pump.fun 6h
replay, mature-coin edition: it waits 300+ slots after creation, then buys
coins with 1.5-20 SOL real reserve, 16+ buys, buy/sell volume at least 2.5,
and strong recent flow (net +0.3 SOL over 150 slots from 9+ buyers). Small
0.03 SOL stakes, +30% / -5% / trailing / time exits, re-entry after a
3000-slot cooldown, 0.011 SOL guardrail probes.

Dev-window local simulator backtest: -0.0066 SOL over 25 round-trip coins
and 50 fills, versus -0.067 SOL for a loose-filter variant. Paper money
only. Run: `node main.ts` (Node 22.18+). The vendored shim in `vendor/` is
the make.fun SDK; the strategy is original.
