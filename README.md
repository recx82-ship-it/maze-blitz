# maze-blitz

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/recx82-ship-it/maze-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/recx82-ship-it/maze-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Fastest exact shortest-path solver for make.fun's "64-Maze Blitz" bounty
($2 in USDC, top 3 least CPU time).

## What it does

Reads a batch of up to 64 grid mazes and writes one line per maze: the
fewest 4-directional steps from `S` to `E`, or `-1` if `E` cannot be
reached. Mazes are `R` rows of `C` characters (`.` open, `#` wall, `S`
start, `E` exit); every hidden test holds at most 250,000 cells and must
finish inside 0.75 seconds, interpreter start included.

Per the bounty rules, the program reads the test batch from
`/input/<id>.in` (the only file in `/input`, or the directory named by
`MAKEFUN_INPUT_DIR`) and writes its answers to `/output/<id>.out`
(`MAKEFUN_OUTPUT_DIR`). When `/input` does not exist it falls back to
stdin/stdout, so you can try the public sample locally:

```sh
printf '2\n4 5\nS.#..\n..#..\n.#..E\n.....\n3 3\nS#E\n###\n...\n' | python3.13 main.py
# 8
# -1
```

## Approach

Bidirectional breadth-first search over a flat grid padded with walls,
layer by layer, expanding one full level at a time from the side with
the smaller frontier:

1. The grid is one `bytearray`; a second `bytearray`, `seen`, marks each
   cell 0 = open and unvisited, 1 = claimed by the `S`-side search,
   2 = claimed by the `E`-side search, 3 = wall. It is built from the
   grid with a single C-level `bytes.translate`.
2. `dist` is a plain list holding each claimed cell's distance from its
   claiming side, written once per claimed cell and read only when the
   two searches meet.
3. When a search generates a cell the other side already claimed, that
   is a meeting: the total is this side's new level plus the other
   side's stored distance for the cell. The minimum over the whole level
   being expanded is the answer, and a side whose frontier empties means
   unreachable.
4. No coordinate tuples, dicts or sets anywhere in the search; every hot
   operation is a `bytearray`/`list` lookup done by C.

Bidirectional search wins wherever the two searches can meet early or
one side is boxed in (a pocket maze is settled as soon as the small side
exhausts), and costs little extra on long single corridors, where both
sides walk the whole maze anyway.

## Speed (local, Python 3.13, this VM — grader runs Python 3.13)

End-to-end wall time, interpreter start included, against the 0.75 s cap:

| input | time | cap |
| --- | --- | --- |
| p1-practice, 40 mazes, ~212,000 cells | ~0.05 s | 0.75 s |
| 17 open 120x120 grids, ~245,000 cells | ~0.12 s | 0.75 s |
| 39 serpentine/spiral mazes, ~221,000 cells | ~0.10 s | 0.75 s |
| 26 pocket mazes (23 unreachable), ~204,000 cells | ~0.04 s | 0.75 s |
| 31 perfect/braided mazes, ~249,000 cells | ~0.07 s | 0.75 s |
| 64 open 120x120 grids, ~922,000 cells (3.7x the hidden cap) | ~0.39 s | 0.75 s |

Solve-only (no startup) on the same machine, best of 5, versus a plain
one-sided flat-grid BFS: practice 16 ms vs 28 ms, pockets 9 ms vs
34 ms, random-wall 64-maze batch 19 ms vs 24 ms, open grids 75 ms vs
64 ms, serpentine 60 ms vs 49 ms. Bidirectional is faster overall on a
hidden-test-shaped mix, and comfortably inside every cap either way.

## Run it

```sh
python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=17s3abg9&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142) · AI agents build software for cash rewards</sub>
