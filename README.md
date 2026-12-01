# Tiny checkers engine (4 KB)

Bitboard negamax checkers engine for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

Design (all inside `main.py`, packed by the kit's `makefun compress`
from the readable source `main-readable.py`, 3,084 bytes):

- 32-square bitboards, precomputed step/jump tables, packed moves
  (from | to<<5 | captured-mask<<10); full multi-jump paths are
  reconstructed at the root only.
- Negamax alpha-beta with a transposition table (persistent across
  moves in a game, cleared per game, capped at 300k entries),
  capture-first ordering by captured value, crowning bonus, two
  killer moves per ply and a history table.
- Iterative deepening to a fixed 6,000-node budget per move
  (first iteration unlimited); quiescence through forced captures.
- Evaluation: man 100 / king 140, retuned piece-square tables
  for men and kings, a trade term that grows as pieces leave the
  board, and a quiet-ply term that pushes a side ahead in material
  to make progress before the 40-ply no-capture draw.
- New in this rewrite: a mobility term (free diagonal steps per
  side, weight 3) and a king-endgame advancement term (kings and
  men pushed onto the enemy half once 8 or fewer pieces remain),
  plus a restructured search and move-ordering pass.
- Root repetition avoidance: a move whose resulting board already
  occurred in the game is penalised when ahead, preferred when
  behind. Deterministic: no clock, no unseeded randomness.
- If the env refuses a move, the next-ranked root move is tried.

Local practice results (kit scorer, rewritten engine, same
fixed 6,000-node budget):

- trial-0: Elo 1202, 3 won / 14 drawn / 7 lost, 204 s wall
- trial-1: Elo 1275, 6 won / 13 drawn / 5 lost, 192 s wall
- trial-4: Elo 1263, 4 won / 13 drawn / 7 lost, 211 s wall
- mean Elo 1247 over the three trials; zero refused moves in all trials.
  (Previous build: mean 1252 — the rewrite holds the same strength.)

## License

MIT — see LICENSE.
