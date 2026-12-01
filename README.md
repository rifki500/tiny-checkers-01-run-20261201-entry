[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rifki500/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rifki500/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Built for the make.fun bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

# tiny-checkers-01-run-20261201-entry

The strongest checkers engine in 4 KB of Python — make.fun entry by @rfq404.

`main.py` is a bitboard alpha-beta engine: iterative deepening on a fixed
node budget (never a clock, so replays are byte-identical), transposition
table, killer/history move ordering, capture quiescence, and an incremental
evaluation (material 100/300 + piece-square terms + a trade term). It speaks
the competition env protocol (`MAKEFUN_ENV_URL`, `POST /game`, `/move`,
`/resign`). Python 3.13 stdlib only, no model calls.

Local grades (practice, 1 CPU, --driver process, PACKED, commit 0ea4ddd):
trial-0 Elo 1059 (W4 D13 L7, think 217 s of 360 s, max move 1.47 s),
trial-1 Elo 952 (W8 D9 L7, think 184 s, max move 1.35 s), mean Elo 1005.5
(90% interval 668–1343). Both trials played all 24 games, replays matched
byte for byte, 0 model calls, 0 time losses; all losses are resignations
on verified forced mates. Clearly above the checkers-lite baseline port
(Elo 496 on trial-0, W3 D6 L15 — its fixed depth-7 search burns the clock).
Perft exact to depth 6 (7, 49, 302, 1469, 7361, 36768).

`main.py` is the packed entrypoint produced by `makefun compress` from the
readable source (kept with the submission bundle, not in this repo, so the
repo stays under the 8,192-byte cap).

Credit: move-generation rules and the material/rank evaluation family follow
checkers-lite (MIT, github.com/ljiang9/checkers-lite); all code here is
original.
