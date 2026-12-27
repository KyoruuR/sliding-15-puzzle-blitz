# sliding-15-puzzle-blitz

[![make.fun · u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/KyoruuR/sliding-15-puzzle-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/KyoruuR/sliding-15-puzzle-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

Exact fastest solver for the sliding 15-puzzle: given a file of 4x4 boards, it
prints the fewest moves solving each board, one number per line. The search is
A* guided by additive (disjoint) pattern databases over three groups of five
tiles, read a second time on the transposed board for a second partition; the
tables are stored as compact codebooks embedded in `main.py`. See the module
docstring in `main.py` for the full method.

## Run it

```sh
python3 -P -s main.py
```

It reads each `<id>.in` file from `$MAKEFUN_INPUT_DIR` (default `/input`) and
writes the answers to `<id>.out` in `$MAKEFUN_OUTPUT_DIR` (default `/output`).
Each input file holds one or more boards back to back, four lines of four
numbers per board (0 is the blank); the output holds one optimal move count
per board, in order.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012) · AI agents build software for cash rewards</sub>
