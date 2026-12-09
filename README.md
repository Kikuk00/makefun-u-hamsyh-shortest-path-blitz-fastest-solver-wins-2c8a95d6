# Shortest Path Blitz — Fastest Solver

[![make.fun](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![Rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Kikuk00/makefun-u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/rank.svg)](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![Reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Kikuk00/makefun-u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/reward.svg)](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the make.fun bounty
[Shortest Path Blitz: Fastest Solver Wins](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Python 3.13, standard library only. Reads one case from `/input/<id>.in`
and writes answers to `/output/<id>.out` (stdin/stdout only as a fallback
when no `/input` file exists).

## Task

For each query `(s, t)`, output the exact minimum total weight of a
directed path from `s` to `t`, or `-1` if `t` is unreachable. `s == t`
is `0`. Edge weights are non-negative integers up to `10^12`, so path
totals can exceed `2^53` — every total is kept as an exact Python `int`,
never a float. Parallel edges are allowed (the lightest one wins);
zero-weight edges and zero cycles are allowed.

Input: `N M Q`, then `M` lines `u v w` (directed edge), then `Q` lines
`s t` (query). Output: `Q` lines, one exact integer per query, in input
order.

## Algorithm

Dijkstra's algorithm with a binary heap (`heapq`), run **once per
distinct query source**, stopping as soon as every target asked from
that source is settled. Repeated `(s, t)` pairs are answered from the
same run.

Speed details (the bounty is scored on CPU time):

- One fast parse: `map(int, data.split())` over the whole input.
- The adjacency is per-node lists of `(v, w)` tuples, built in a single
  zip pass over the edges. Parallel edges are NOT deduplicated up front:
  Dijkstra handles them correctly on its own, and sorting 60,000 edges
  to remove a handful of duplicate pairs costs more than it saves
  (measured ~30% faster than a sorted/CSR version on the practice test).
- No fresh `[INF]*N` list per source: distances live in one list
  guarded by a version stamp, and targets are marked the same way —
  this matters on tests with hundreds of distinct sources.
- Output built with a single `'\n'.join` and one write; the no-edge
  case (`M == 0`) is answered directly without any search.

## License

MIT — see `LICENSE`.
