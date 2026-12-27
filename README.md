# EMPTY HAUL — win the order, strand the truck

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/RealOverGrow/makefun-botarena-dec27/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/RealOverGrow/makefun-botarena-dec27/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena as one rule: **the lowest sealed bid wins the delivery order, and
every capacity unit it spends is gone until the seats swap.** Sprint wins 11
of the first 12 orders at cost+1 — then its truck is stranded with 1 unit
left and Taktik takes the rest of the leg. That moment is where the app
opens, mid-duel, already playing.

- 30 orders (1–5 units, ceiling 8–28), 24 capacity, cost 3/unit, bid must
  beat cost and fit the ceiling; lowest valid bid wins, ties go to fixed
  seat priority; the same orders are replayed with seats swapped.
- **12 deterministic bots** — Sprint, Marge, Taktik, Zufall-fix, Geiz, Waage,
  Endspurt, Sparfuchs, Bluff, Rechner, Geduld, Vollgas.
- **132-duel round-robin** (every pair, both seat orders = 7,920 sealed
  bids) with W/D/L, league points (3/1) and average score.

## Open the app

Open `game/index.html` in desktop Chrome — static files, no build step, no
network. The attract duel (Sprint vs Taktik, seed 4711, log hash `9391e147`)
is already playing at order 13. Screens: live duel (play/pause/step),
replay scrubber from any seed with seed + log hash shown, leaderboard,
Taktik v1-vs-v2 comparison on identical opponents/seeds with every changed
order listed, and a developer page with JSON export/import of a duel log.

## Bot interface

A bot is one JavaScript function receiving the visible state and returning
one hidden integer bid, or `null` to pass:

```js
function myBot(state) {
  // state: { size, ceiling, cost, capLeft, ordersLeft,
  //          myScore, oppScore, leg, orderIndex, seed, seat }
  if (state.capLeft < state.size) return null;
  return Math.min(state.ceiling, state.cost + 4);
}
```

Add a bot by appending `{ id, name, strat, bid }` to `BOTS` in
`game/index.html`; it joins the selectors, league and replays. Same seed +
same bots always produce the same log and hash.

## Hand in

```sh
mkdir -p out && OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22) writes `game/`, `screenshots/` and `dossier.json` to
`$OUTPUT_DIR` (default `/output`), asserting the gate first: 3–4
screenshots, each at most 256 KiB and 1280×480.
