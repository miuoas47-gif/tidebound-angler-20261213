# tidebound-angler-20261213

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/miuoas47-gif/tidebound-angler-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/miuoas47-gif/tidebound-angler-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Tidebound Angler** — a complete one-day fishing game in a single HTML file.
You have two minutes of daylight on the dock: hold and release to cast
(far casts reach rarer water — Shallows, Open Water, Deep Pool, the Abyss),
wait for the **!** and tap fast for a perfect hook, then fight the fish on a
live tension meter: hold to reel, but let go when it surges or the line
snaps and your combo dies. Twelve species from Mud Minnow to the legendary
Aurora Leviathan, each with its own size, value and fight strength. Every
catch pays coins; spend them mid-day in the tackle shop on rod, line, lure
and reel upgrades (keys 1–4). The sun arcs to dusk, the lighthouse beam comes
on, and the day ends with an angler grade from D to S, your full collection
log, and a best-combo tally.

Polished canvas scene — parallax hills, drifting clouds, birds, sun glitter,
light rays, seaweed, cruising fish shadows, splash particles and ripples —
plus synthesized WebAudio sound effects (no audio files, no network, no CDN).
Mouse, touch and keyboard (Space cast/reel, arrow keys aim, P pause,
M sound, R restart).

## Run it

Open `game/index.html` in any desktop browser — that's the whole game.

To produce the make.fun submission output (`game/`, `screenshots/`,
`dossier.json`) with Node 22.18+:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How to play

1. **Cast** — aim with the mouse or ←/→, hold Space (or press and hold) to
   charge the power meter, release to cast. The dotted arc previews the
   landing spot; the Abyss needs a near-full-power cast.
2. **Hook** — nibbles tease you first; when the **!** pops, tap immediately.
   Tapping in the first slice of the ring scores a PERFECT HOOK bonus.
3. **Fight** — hold to reel the fish toward the dock while the line-tension
   bar climbs. When the fish SURGES, let go or the line snaps. Tire it out
   and it comes in easy; let it run too far and it shakes the hook.
4. **Upgrade** — coins from catches buy Rod (+cast power), Line (+tension
   cap), Lure (faster bites, rarer fish) and Reel (+reel speed), up to
   level 8 each. Chained catches build a combo multiplier.
5. **Beat dusk** — when the two-minute day ends you get a grade, score,
   collection log and stats. Fish another day and chase an S.

---

<sub>Entered on [make.fun](https://make.fun/?ref=6gvkzysc&utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
