# Tiny Checkers

A deterministic checkers engine in under 4 KB of Python, built for the
make.fun Tiny Checkers bounty.

It plays 8x8 English draughts against the house ladder through the contest
env: bitboard move generation with compulsory multi-jumps, negamax search
with alpha-beta, a transposition table, killer moves and a history table,
capture-extension quiescence, and a fixed 20,000-node budget per move —
no clock, no randomness, so every replay plays the same game.

Run it as `python3 main.py` with `MAKEFUN_ENV_URL` set to the env.
