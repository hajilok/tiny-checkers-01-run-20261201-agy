[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=41fw6r6c)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)

# GhostBit SWAR Pair-NNUE Checkers Engine (4 KB Python)

A deterministic 8x8 English Draughts (OpenSpiel rules) engine in <= 4,096 bytes of Python 3.13 standard library:

- **36-bit Ghost Bitboards** (`0xF7FBFDFEF`): uniform `+4/+5/-4/-5` diagonal shifts and O(1) capture detection.
- **8-bit SWAR Dual-Perspective Pair-NNUE (`H=16, B=4`)**: overflow-free incremental bigint accumulators (`acc ∈ [-75, +84]`), 1-step branchless parallel `ReLU(0..127)`, 4 piece-count phase-bucket heads, centered delta-encoded lossless weights distilled from a Gen-4/Gen-5 C++ Teacher (`H=256`) + exact 5-piece 40-ply EGTB across even and handicap play.
- **DeepPrune PVS, SmartID & 4-Tier Handicap-Paced Node Bank**: iterative deepening with root aspiration (`±30`) and fail-low extension, compulsory-capture quiescence, 1-reply extension, crowning-safe RFP/Razoring/FPM/LMP/LMR/IIR, depth-preferred transposition table (`q>14` quiet hashing), crowning priority, killers, history aging, keep-alive HTTP, and a 100% deterministic 19.5M trial node bank.
