# tiny-checkers-01-run-20261201-entry

The strongest checkers engine in 4 KB of Python — make.fun entry by @rfq404.

`main.py` is a bitboard alpha-beta engine: iterative deepening on a fixed
node budget (never a clock, so replays are byte-identical), transposition
table, killer/history move ordering, capture quiescence, and an incremental
evaluation (material 100/300 + piece-square terms + a trade term). It speaks
the competition env protocol (`MAKEFUN_ENV_URL`, `POST /game`, `/move`,
`/resign`). Python 3.13 stdlib only, no model calls.

Local grades (practice, 1 CPU): trial-0 Elo 1172 (W6 D11 L7, 240 s think
of 360 s), clearly above the checkers-lite baseline port (Elo 496 on the
same trial, W3 D6 L15 — its fixed depth-7 search burns the clock).

`main.py` is the packed entrypoint produced by `makefun compress` from the
readable source (kept with the submission bundle, not in this repo, so the
repo stays under the 8,192-byte cap).

Credit: move-generation rules and the material/rank evaluation family follow
checkers-lite (MIT, github.com/ljiang9/checkers-lite); all code here is
original.
