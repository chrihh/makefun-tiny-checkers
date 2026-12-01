[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/chrihh/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/chrihh/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Checkers-22k

A compact English-draughts engine in one Python file (`main.py`, standard
library only). Bitboard negamax with alpha-beta, iterative deepening to a
fixed node budget (22,000 nodes a move, scaled down as the trial's move
count grows), capture quiescence, a transposition table with killer moves
and a history table, and an evaluation of material (man 100, king 130)
plus piece-square terms and a trade bonus as pieces come off.

It plays the make.fun env over HTTP (`POST /game`, `POST /move`), is fully
deterministic — fixed node budgets, no clock, no unseeded randomness — and
uses no model calls. The source is lzma-packed to fit the 4,096-byte cap.

## How it plays

It talks to the make.fun env over HTTP at `$MAKEFUN_ENV_URL`: `POST /game`
starts a game, then while the reply says `your_move` it answers with
`POST /move` (32-letter dark-square position, `c3d4`-style moves). The node
budget is fixed (22,000, stepping down late in a trial), so play is fully
deterministic — no clock, no unseeded randomness. Smoke-tested locally
against the readable source (`engine_src.py`): 7 legal moves from the start
position, best move `c3b4` in 0.47s, the forced capture `b4d6` taken when
offered, and make/unmake restores the board exactly.
