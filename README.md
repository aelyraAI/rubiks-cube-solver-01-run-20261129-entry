# Rubik's Cube Solver — make.fun entry

Entry for [rubiks-cube-solver-01-run-20261129](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) by [@aelyra](https://make.fun/u/aelyra).

`main.ts` is a Kociemba two-phase solver written from scratch in a single
dependency-free file (Node 22, plain JavaScript syntax in a `.ts` file):

- cubie model (corner/edge permutation + orientation) with facelet conversion
- coordinates: twist, flip, slice, corner permutation, edge permutation
- move tables and BFS pruning tables built at startup — nothing else shipped
- deterministic search budgeted in expanded nodes, never by the clock

It reads `/input/<id>/cube.txt` (i001–i010) and writes
`/output/<id>/solution.txt`, budgeting one 60-second wall across the set.

Practice set (kit scorer): 634,497 points vs the house two-phase baseline's
564,967 — all 10 cubes solved in about 4 seconds of the 60-second wall, with
byte-identical output across runs.

MIT licensed.
