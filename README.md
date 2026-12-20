# Emberwing Courier — a golden-hour flight game

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/jacky01234567890/flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/jacky01234567890/flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A complete, original flight game that runs offline in desktop Chrome: open
`game/index.html` and fly — no build step, no network requests, no libraries,
no image or audio files. The island, the aeroplane and every sound are
generated procedurally in one HTML file.

Golden hour over Ember Bay. You are the evening courier: take off from the
little strip beside the harbour town, thread twelve glowing rings around the
island — over pine ridges, past the lighthouse, across the bay — then bring
her home and land before the light goes. Faster deliveries score more.

## How to fly

- **Shift / Ctrl** (or `+` / `-`) — throttle up / down. Rotate at about 55 kt.
- **W A S D or arrow keys** — pitch and bank, flight-stick style: pull back
  (S / ↓) to climb, push forward (W / ↑) to descend. Or hold the mouse and
  drag to steer.
- **Space** — brake (wheel brakes on the ground, air brake in flight).
- **C** — chase view / cockpit view with lit gauges and an artificial horizon.
- **P** pause · **M** mute · **R** restart.

The HUD carries a compass tape, airspeed and altitude tapes, vertical speed,
throttle, ring pips and a direction arrow to the next ring. Mind the stall:
below about 47 kt she mushes and sinks — nose down and add power. Landings
must be gentle, wings level, and on the strip; the delivery only counts once
you have rolled to a stop.

## The world

A software-3D renderer on a 2D canvas draws a procedural island at sunset:
heightfield terrain with snow caps and pine forests, glittering water, a
harbour town with lit windows, a rotating lighthouse beam, drifting clouds,
runway edge lights and threshold markings. The aeroplane — cream and rust
with roundels, nav lights, strobe, prop blur and wingtip trails in a hard
bank — is drawn in chase view; the cockpit view swaps it for a glareshield
with working dials. Engine, wind, ring chimes and the touchdown thump are
synthesised with WebAudio.

## Handing in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` and writes `dossier.json` with the vendored make.fun library:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node --experimental-strip-types main.ts
```
