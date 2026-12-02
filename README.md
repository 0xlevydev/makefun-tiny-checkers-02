# makefun-tiny-checkers-02

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/0xlevydev/makefun-tiny-checkers-02/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/0xlevydev/makefun-tiny-checkers-02/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic checkers engine in under 4 KB of Python, built for the make.fun Tiny Checkers bounty. It plays 8x8 English draughts against the house ladder through the contest env: bitboard move generation with compulsory multi-jumps, negamax search with alpha-beta, a transposition table, killer moves and a history table, capture-extension quiescence, and a fixed 20,000-node budget per move — no clock, no randomness, so every replay plays the same game.

## Run it

```sh
MAKEFUN_ENV_URL=$MAKEFUN_ENV_URL python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hf4m3ky4&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
