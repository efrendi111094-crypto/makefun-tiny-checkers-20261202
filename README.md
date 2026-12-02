# Tiny Checkers Engine — bitboard alpha-beta, 10,000–22,000-node search, mobility eval, 1,202 Elo practice

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/efrendi111094-crypto/makefun-tiny-checkers-20261202/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/efrendi111094-crypto/makefun-tiny-checkers-20261202/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) (v2).

**How it plays:** bitboard alpha-beta with a transposition table keyed on a
single integer, killer + history move ordering, and quiescence through forced
captures (a leaf never has a capture pending). Iterative deepening to a fixed
cumulative node budget per move — 10,000 nodes in the opening, 15,000 in the
midgame, 22,000 in the endgame — so the search is fully deterministic and
never touches a clock. The evaluation is from Black's side: man 100, king
140, advancement and centre-file piece-square tables, back-rank guard, a
trade bonus that grows as pieces come off, and net mobility counted with
bitboard shifts.

**Speed:** a bitboard capture-presence test skips the jump search in quiet
positions and mobility is counted by shifts instead of per-piece loops —
about 65,000 nodes/second, roughly 2.5× the v1 engine.

**Practice (local, trial-0, packed `main.py`):** 1,202 Elo (4W/17D/3L),
replay matched byte for byte, 278 s of the 360 s clock. v1 scored 1,186 Elo
on the same instance. Two things the trials taught: raising the budgets
past 13k/20k/30k nodes made the engine hit the 360 s clock — the last games
were lost on time and the run turned nondeterministic (replay mismatch), so
the budgets are capped where the clock still has a comfortable margin; and
the deeper search converts draws into wins against the depth-8 house
engine (3W/6D/4L) while the depth-6 engine is beaten or drawn (3W/7D/0L in
an earlier run).

## Run it

```sh
python3 main.py
```

The engine speaks the competition protocol over HTTP (see the kit). It needs
only the Python 3.13 standard library and reads no other file.

---

<sub>Entered on [make.fun](https://make.fun/?ref=tzrh51cg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
