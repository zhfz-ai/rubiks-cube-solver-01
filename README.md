# Rubik's Cube solver — two-phase, short solutions

A fast, deterministic Rubik's Cube solver for make.fun's
"Build the best Rubik's Cube solver, 29 November 2026" bounty. One program,
`main.ts`, reads every scrambled 3×3 cube in `/input/<id>/cube.txt` (54-letter
facelet string, Kociemba order) and writes a short move string to
`/output/<id>/solution.txt` — all 10 cubes in one run, well inside the
60-second wall.

## Algorithm

Herbert Kociemba's two-phase algorithm, implemented from scratch in a single
dependency-free file (Node 22, no install step):

- **Phase 1** drives the cube into the subgroup `<U, D, R2, F2, L2, B2>` using
  corner-twist (2,187), edge-flip (2,048) and E-slice coordinates, with
  breadth-first pruning tables built once at startup.
- **Phase 2** solves inside the subgroup with corner/edge permutation
  coordinates and their pruning tables.
- The search is iterative-deepening with node budgets — it counts search
  nodes, never the clock — so two runs write byte-identical solutions.

## What makes it beat the house baseline

The house baseline takes the *first* two-phase solution of at most 22 moves.
This solver, per cube:

1. **Secures** a first solution of at most 22 moves, so no cube is ever left
   unsolved (an unsolved cube scores 0).
2. **Improves** to at most 21 moves on the cube *and on its inverse* — solving
   the inverse cube and inverting the moves often yields a much shorter
   two-phase solution for the same cube — keeping the shortest found.
3. **Deepens** cubes still at 20+ moves with a further search for at most
   20 moves on both the cube and its inverse, within a fixed node budget.
4. **Self-checks**: every emitted solution is replayed on the cube before it
   is written; a solution that does not solve the cube is never emitted.

## Run

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` default to `/input` and `/output`
(the harness mounts).

## Measured performance

- Practice set (kit): **686,184 / 1,000,000** — 10/10 solved, lengths
  16–21 moves (house baseline on the same set: 564,967, all 21–22 moves).
- 20 freshly drawn random scrambles (same 16–18 move distribution as the
  generator): 20/20 solved, mean 18.6 moves, mean 744 points per cube.
- Deterministic: two runs on the same set write byte-identical outputs.
- Runtime: ~21 s for 10 cubes locally (single thread, incl. table build),
  inside the 60 s wall.
