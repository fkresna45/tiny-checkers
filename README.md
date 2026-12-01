[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fkresna45/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fkresna45/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers — original bitboard engine

One file, `main.py` (Python 3.13 standard library only), at most 4,096 bytes
as committed. It plays English draughts (OpenSpiel dialect) through the
`MAKEFUN_ENV_URL` protocol (`/game`, `/move`, `/resign`).

## How it works

- **Bitboards**: black/white/kings as 32-bit masks over the 32 dark squares,
  with precomputed step/jump tables.
- **Move generation**: recursive multi-jump with mandatory-capture rule,
  dedup by (from, to, captured); crowning ends a man's jump.
- **Search**: negamax alpha-beta with iterative deepening to depth 64,
  a fixed **10,000-node budget per move** (shared across depths, so the
  trial clock is never blown), a transposition table, killer moves and a
  history table, and capture-only quiescence.
- **Evaluation**: the house's own formula — man 100, king 130, advance /
  centre / edge / back-rank piece-square tables, king centralisation, and
  a trade term — so the engine values positions the way the ladder does.
- **Deterministic**: fixed node budget, never clock-based; the only
  randomness would come from `MAKEFUN_TRIAL_SEED` (none is used). No
  model calls, no file reads, no imports beyond the standard library.

## Local results

Practice (kit `grade-local`, process driver, 7 trials): **mean Elo 1,208**
(range 1,167–1,256; 14 wins, 126 draws, 28 losses), wall 125–167 s per
trial. Full report in `05-solusi-v2.md` in the run folder.

## Layout

- `main.py` — the entry (packed with `makefun compress`; readable source
  is sent beside the transcript bundle, see `02-solusi.md`).
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file for wallet
  `689QYdvpKVAqUMeRqanZaE8HbBY4B3SEDDxi5Zi785Dp`.
