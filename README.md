[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=41fw6r6c)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)

# GhostBit SWAR Pair-NNUE Checkers Engine (4 KB Python)

A deterministic 8x8 English Draughts (OpenSpiel rules) engine in <= 4,096 bytes of Python 3.13 standard library:

- **36-bit Ghost Bitboards** (`0xF7FBFDFEF`): uniform `+4/+5/-4/-5` diagonal shifts and O(1) capture detection.
- **16-bit SWAR Dual-Perspective Pair-NNUE (`H=16, B=6`)**: overflow-free incremental bigint accumulators, branchless parallel `CReLU(0..31)`, 6 phase-bucket heads, delta-encoded weights distilled from a deep C++ Teacher NNUE + exact 5-piece OpenSpiel 40-ply EGTB across even and handicap play.
- **DeepPrune PVS & Deterministic Trial Node Bank**: iterative deepening, compulsory-capture quiescence, 1-reply extension, RFP/Razoring/FPM/LMP/LMR/IIR, depth-preferred transposition table, killers, history aging, 40-ply draw scaling, and 100% deterministic node allocation.
