# Tiny checkers engine (4 KB)

Bitboard negamax checkers engine for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

Design (all inside `main.py`, packed by the kit's `makefun compress`
from the readable source `main-readable.py`, 2,566 bytes):

- 32-square bitboards, precomputed step/jump tables, packed moves
  (from | to<<5 | captured-mask<<10); full multi-jump paths are
  reconstructed at the root only.
- Negamax alpha-beta with a transposition table (persistent across
  moves in a game, cleared per game, capped at 300k entries),
  capture-first ordering by captured value, crowning bonus, two
  killer moves per ply and a history table.
- Iterative deepening to a fixed 6,000-node budget per move
  (first iteration unlimited); quiescence through forced captures.
- Evaluation: man 100 / king 140, house-style piece-square tables
  for men and kings, a trade term that grows as pieces leave the
  board, and a quiet-ply term that pushes a side ahead in material
  to make progress before the 40-ply no-capture draw.
- Root repetition avoidance: a move whose resulting board already
  occurred in the game is penalised when ahead, preferred when
  behind. Deterministic: no clock, no unseeded randomness.
- If the env refuses a move, the next-ranked root move is tried.

Local practice results (kit scorer, post-opening rebuild):

- trial-0: Elo 1293, 8 won / 9 drawn / 7 lost, 131 s wall
- trial-1: Elo 1217, 4 won / 13 drawn / 7 lost, 149 s wall
- trial-4: Elo 1245, 4 won / 14 drawn / 6 lost, 154 s wall
- mean Elo 1252 over the three trials; zero refused moves in all trials.

## License

MIT — see LICENSE.
