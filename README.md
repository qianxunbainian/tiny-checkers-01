# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/qianxunbainian/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/qianxunbainian/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong 8x8 English draughts engine in under 4 KB of Python. It plays a
whole make.fun trial through the contest env: an alpha-beta search with a
transposition table, killer and history ordering, and a quiescence search
that follows forced captures to a quiet leaf, over a hand-written
evaluation (material, advancement, centre squares, back-rank guards and
an endgame term that magnifies a material lead). The search runs to a
fixed node budget of 20,000 nodes a move, never to a clock, so a replay
plays the same moves. The readable source is checkers_src.py, kept in
this folder; main.py is its packed form, made by the kit's compress.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=nypxb97t&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
