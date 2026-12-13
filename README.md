# Lantern Bay — One Good Day

A complete fishing game in one static page: cast at dawn, sell by lantern-light.
Every day is worth exactly what you catch — and the bay keeps a few secrets.

![Lantern Bay](screenshots/1-start.jpg)

## How to play

- **A / D** (or ← / →) — walk the dock
- **Hold SPACE** (or mouse) to charge the cast, **release** to throw.
  Farther casts land in deeper water, and deeper water holds rarer fish.
- Wait for the bobber to dip and the **!** to flash, then **press SPACE to strike**.
- **Hold SPACE to reel, release to cool the tension.** Keep the needle in the
  green: too long in the red snaps the line, a slack line lets it shake free.
- **S** opens the harbour shop & catch log: sell your basket, then upgrade your
  rod, line, bait and lantern (keys **1–4**, sell with **V**).
- A day runs 06:00–19:00. Dusk brings bigger fish; the lantern makes evening
  catches worth more. At day's end the log shows what the day was worth, and
  the next day starts with your coins and upgrades kept.
- **M** mutes the little WebAudio blips.

Eight original species from Pebble Minnow to the legendary Moon Pearl
Sturgeon, each with its own art, weight range, fight strength and price.
Fish shadows cruise the bay and gather at your bobber; the sky, sun and
water change colour as the day passes.

## Run it

Static files, no build step, no network requests:

```sh
node serve.ts        # then open http://localhost:8080
```

or open `game/index.html` in desktop Chrome. Screenshot scenes are staged
deterministically with `?shot=start|play|catch|shop&seed=7`.

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `/output/dossier.json`
with `buildDossier` from the vendored `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
