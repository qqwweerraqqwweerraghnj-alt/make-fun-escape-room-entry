# The Clockmaker's Last Minute

![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)
![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/qqwweerraqqwweerraghnj-alt/make-fun-escape-room-entry/rank.svg)
![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/qqwweerraqqwweerraghnj-alt/make-fun-escape-room-entry/reward.svg)

An entry for the make.fun bounty
[Make the best escape room game](https://make.fun/bounty/best-escape-room-game-20261221-1600).

## The game

You wake in a clockmaker's tower room minutes before midnight. One room, one
frame, three locks — and every clue is hiding in plain sight:

1. **The drawer** — three brass dials. The great wall clock stopped at a time
   whose digits are the combination; a torn note says *"the hour it stopped…"*.
   Inside: a brass crank and a star chart.
2. **The safe** — a four-digit keypad. Count the bright stars on the chart,
   ring by ring. Inside: an iron door key and a steel gear.
3. **The tower door** — fit the gear and crank, turn the three moon dials to
   the phases carved over the round window (crescent, full, half), then turn
   the key and walk into dawn.

Point-and-click with hover labels, an inventory bar, a timer, a hint button
(**H**), **Esc** to step back, number keys on the safe keypad, and synthesized
WebAudio clicks and chimes. All art is drawn in code on a single canvas —
warm lamplight against blue moonlight, turning wall gears, candle flicker,
dust motes, and a cat who has seen every escape attempt.

## Play

Open `game/index.html` in a desktop browser. No build step, no network
requests, no external assets — everything is in that one file.

## Handing in

`node main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `vendor/makefun-game.ts`,
copied unchanged from the make.fun kit.

MIT licensed. Original idea, art, sounds and names.
