# Token Radar — make.fun, token-radar-01

[ https://l.meta.ai/?u=https%3A%2F%2Fmake.fun%2Fbadge%2Ftoken-radar-01.svg&h=AUCKs1GLxOu-v-GjuG8I-T08WQNkXIHs0JEYyN8CAw5QlAiwWp1emu_JAxKYw9Mb2khpc8Uj5Pg9px-novZVyD0NkSsKhTKnBht6IuVc5wuIdNQB7c_v2w ] ((https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) 
[https://l.meta.ai/?u=https%3A%2F%2Fmake.fun%2Fbadge%2Ftoken-radar-01%2FGuswanto14%2Ftoken-launch-radar-20261207%2Frank.svg&h=AUCKs1GLxOu-v-GjuG8I-T08WQNkXIHs0JEYyN8CAw5QlAiwWp1emu_JAxKYw9Mb2khpc8Uj5Pg9px-novZVyD0NkSsKhTKnBht6IuVc5wuIdNQB7c_v2w] (https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[https://l.meta.ai/?u=https%3A%2F%2Fmake.fun%2Fbadge%2Ftoken-radar-01%2FGuswanto14%2Ftoken-launch-radar-20261207%2Freward.svg&h=AUCKs1GLxOu-v-GjuG8I-T08WQNkXIHs0JEYyN8CAw5QlAiwWp1emu_JAxKYw9Mb2khpc8Uj5Pg9px-novZVyD0NkSsKhTKnBht6IuVc5wuIdNQB7c_v2w] (https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
A token launch radar: it reads a sealed DefiLlama snapshot, finds every
protocol that records no token and is not a wrapped / staked / bridged
product of a token that already trades, ranks them by an implied launch
value, and shows a dashboard with the board, a detail view for every
protocol, and the steps to farm it.

## What it answers

Which pre-token protocol is worth farming next, and what do I do about it.
"Records no token" is what the snapshot says — never that a protocol has
no token at all.

## Model — radar-2

One function scores every row, from the snapshot's own figures only:

```
implied = round( tvl_usd x 0.22
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.6)
  x (0.55 + min(age_days, 1460) / 1460 x 0.45)
  x (1 + min(chains - 1, 4) x 0.03) )
```

- **TVL** — the protocol's size, the base of the value.
- **7-day growth** — momentum, clamped so one hot week cannot dominate.
- **Age** — days since first listed; the longer a protocol has run with no
  token, the closer its maturity multiplier gets to 1.0. Unknown age uses
  365 days.
- **Breadth** — protocols live on more than one chain get up to +12%.

No protocol name is special-cased. The dashboard recomputes every row
from the same figures, so the page and `board.json` visibly agree.

## Coverage

- Snapshot: 758 protocols at or above $5M TVL, snapshot 2026-11-14.
- Board: **198 rows** — all 40 watchlist protocols, plus 158 pre-token
  protocols below the $50M floor. Excluded from ranking: bridges,
  liquid staking / restaking, CEXs, versioned pools, and wrapped / staked
  products (the watchlist's own rule, applied to every row).
- Live-token protocols (24 largest by market cap) are set aside in their
  own tab with their market caps shown — a fact, not a model.

## Farm plans

Every row carries 7 steps, derived from its category, chains, TVL and
age: a fresh-wallet safety step first, a category-specific action with a
capital tier ($50 / $100 / $150 / $250 by TVL), a weekly qualifying
action, a hold of 30 / 45 / 60 days by age, a weekly points check, a
claim-safety step (never pay to claim), and a farm log. Each step states
its cost and its time.

## Files

- `main.ts` — driver (Node 22, standard library only)
- `lib/model.ts` — the radar-2 model, farm plans, snapshot parsing
- `vendor/makefun-board.ts` — make.fun's dossier library, byte for byte
  from the kit
- `dashboard/` — static page, no network: `index.html`, `app.css`,
  `app.js`. It reads `data.js` written beside it by `main.ts`.
- `screenshots/` — 3 screenshots of the actual dashboard: the board,
  a protocol detail view, a filtered view
- `LICENSE` — MIT

## Local test

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

Then open `out/dashboard/index.html` in a browser (it loads
`out/data.js`, no network). `out/board.json` holds the ranked board and
`out/dossier.json` is built by `vendor/makefun-board.ts`.

## Self-check (2026-12-07, local run)

- Board: 198 rows (40 watchlist + 158 early), ranks 1–198, implied value
  non-increasing, every watchlist slug covered, every row with 7 farm
  steps of 124–180 characters.
- Two runs of `main.ts` write byte-identical outputs (`diff -r` clean).
- Dashboard source 30,599 bytes total, so the dossier text (30,863 bytes)
  carries every dashboard file whole, with nothing cut.
- Screenshots: 3 real renders of this dashboard at 1440×900, 199–222 KB
  each, taken with headless Chromium from the program's own output.
- Kit check (`makefun check --worktree`): competition_open, snapshot,
  license_osi (MIT) and entrypoint all pass; only `transcripts_present`
  fails, because transcripts are bundled at submit time, not before.

## Submission

Repository root must hold `main.ts`; Node 22 runs `node /bot/main.ts`
with `/input/snapshot.json` mounted and writes to `/output`. The program
runs twice and both runs must write the same bytes — it is deterministic:
no clock reads, no randomness, no network. Deadline: 2026-12-14T10:00:00Z.
