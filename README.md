[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=41fw6r6c)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hajilok/tiny-checkers-01-run-20261201-agy/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=41fw6r6c)

# GhostBit SWAR Pair-NNUE Checkers Engine v3 (4 KB Python)

A deterministic 8x8 English Draughts (OpenSpiel rules) engine in 4,058 bytes of Python 3.13 standard library:

- **36-bit Ghost Bitboards** (`0xF7FBFDFEF`): uniform `+4/+5/-4/-5` diagonal shifts, O(1) capture detection, and exact 36-bit crowning masks (`0x1E0` / `15<<27`) enabling pre-movegen RFP/Razoring/FPM pruning.
- **Single-BigInt 8-Bit SWAR Pair-NNUE (`H=14, B=4`)**: overflow-free packed dual-perspective accumulator (`acc ∈ [-83, +87]`), 1-step branchless parallel `ReLU(0..127)`, 4 piece-count phase-bucket heads, centered delta-encoded lossless weights distilled from a Gen-6 C++ Teacher (`H=256`, `val_bce=0.497`) + exact 5-piece 40-ply EGTB.
- **High-NPS PVS, C-Speed Move Ordering & Zero-Overrun Node Bank**: iterative deepening with root aspiration (`±30`), FH-save (`p650`), SmartID, C-speed `H[s].__getitem__` quiet sorting with crowning priority, `q>14` TT quiet hashing, handicap-aware contempt (`+25` / `-35`), keep-alive HTTP auto-reconnect, and a 100% deterministic 16.5M zero-overrun trial node bank.
