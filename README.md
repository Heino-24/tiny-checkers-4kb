# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Heino-24/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Heino-24/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (English draughts, OpenSpiel rules) in at most 4,096 bytes of Python 3.13 standard library. Bitboard move generation with compulsory multi-jump captures, negamax alpha-beta with iterative deepening on a fixed node budget, principal variation search, transposition table, killer and history move ordering, MVV-LVA capture ordering (longest chain first), late move reductions, capture-only quiescence, and a material + piece-square evaluation (king 200). Deterministic: no clock, no unseeded randomness, so a trial replays move for move. Practice trials vs the house ladder: ~1,244 Elo mean (trials 0-2), best single trial 1,323.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
