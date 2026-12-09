# Token Radar — token-radar-01

A token launch radar: it reads the sealed DefiLlama snapshot of 2026-11-14
(758 protocols at or above $5M of TVL), ranks the protocols that record no
token by what a launch would be worth, and hands in a dashboard a reader can
use to pick one and farm it.

## What it is

- **The board** — 178 rows: all 40 watchlist protocols, plus 138 early
  pre-token protocols below the $50M watchlist floor, ranked by implied value.
  The 24 largest live-token protocols are set aside in their own view, with
  their market caps, never mixed into the ranking.
- **The model (radar-2)** — one function scores every row from the snapshot's
  own figures, no name special-cased:
  `implied = round(tvl_usd × 0.30 × (1 + clamp(change_7d, −50, 150)/100 × 0.6) × (0.65 + min(age_days, 1460)/1460 × 0.35) × (1 + 0.02 × min(chains − 1, 5)))`
  TVL is the size of the prize, seven-day growth is momentum, age is how long
  the protocol has run with no token on record, and chain breadth is how many
  audiences it reaches.
- **The dashboard** — a sortable, filterable board (search, category, chain,
  minimum TVL, watchlist-only, pre-token/live tabs), a detail drawer for every
  protocol with its model breakdown and a six-step farm plan (action, cost and
  time per step, derived from the protocol's category, chains, TVL and age),
  and a model sandbox: move the sliders and the board re-ranks in the page,
  while `board.json` stays as graded.
- **The language** — a protocol on this board *records no token*. That is what
  the snapshot carries, never a claim it has none.

## Layout

```
main.ts                  the program: snapshot in, board.json + data.js + dashboard + screenshots + dossier.json out
lib/model.ts             the radar-2 model, the farm plans, the board checks
vendor/makefun-board.ts  make.fun's dossier library, byte for byte the kit's copy
dashboard/               index.html, app.css, app.js — the static page, no network
screenshots/             1-board.png, 2-detail.png, 3-filtered.png
```

## Run it

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

Node 22.18 or later (this machine runs 24.22.1). The run is deterministic:
the same snapshot bytes in, the same bytes out.

## Screenshots

Rendered in headless Chromium from the dashboard's own files (see
`screenshots/`): the board, a protocol's detail drawer, and a filtered view.
