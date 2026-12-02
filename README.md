# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/somanybaby/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/somanybaby/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Entry for the [make.fun bounty "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201): an 8x8 English draughts engine in a single `main.py` of at most 4,096 bytes, Python 3.13 standard library only.

## How it plays

- Bitboard move generation over the 32 dark squares (compulsory capture, multi-jumps, crowning ends the move), verified against standard perft counts.
- Alpha-beta search with principal-variation search, a transposition table, killer-move ordering, capture quiescence, and a single-legal-move extension.
- Deterministic node budgets scaled by piece count and game length (no wall clock), sized to stay well inside the trial clock.
- Evaluation: material (man 100, king 200), piece-square terms, runaway-man bonuses, mobility, and a trade-down incentive when ahead.

## Run it

The engine talks to the make.fun env at `$MAKEFUN_ENV_URL`:

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
