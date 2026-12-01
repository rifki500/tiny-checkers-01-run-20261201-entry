# tiny-checkers-01-run-20261201-entry

The strongest checkers engine in 4 KB of Python — make.fun entry by @rfq404.

`main.py` is a bitboard alpha-beta engine: iterative deepening on a fixed
node budget (never a clock, so replays are byte-identical), transposition
table, killer/history move ordering, capture quiescence, and an incremental
evaluation (material 100/300 + piece-square terms + a trade term). It speaks
the competition env protocol (`MAKEFUN_ENV_URL`, `POST /game`, `/move`,
`/resign`). Python 3.13 stdlib only, no model calls.

Local grades (practice, 1 CPU, --driver process, PACKED): to be filled
in after the v6 grade run below; the v5 entry graded trial-0 Elo 1213 /
trial-1 Elo 1177 (mean 1195), clearly above the checkers-lite baseline
port (Elo 496 on trial-0, W3 D6 L15 — its fixed depth-7 search burns
the clock). Perft exact to depth 6 (7, 49, 302, 1469, 7361, 36768).

`main.py` is the packed entrypoint produced by `makefun compress` from the
readable source (kept with the submission bundle, not in this repo, so the
repo stays under the 8,192-byte cap).

Credit: move-generation rules and the material/rank evaluation family follow
checkers-lite (MIT, github.com/ljiang9/checkers-lite); all code here is
original.
