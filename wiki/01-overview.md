# Blur DS — Milestone 8 (Alpha) — Overview

**Blur DS** was a Nintendo DS vehicular-combat kart racer by
Firebrand Games for Bizarre Creations / Activision (2010,
shipped as *Blur: Overdrive*). This repository documents and
re-implements **the feature-complete alpha** — milestone 8 alpha contained all content complete: all 28 circuits, 23 vehicles, 60 race events, 80 challenges, 124 multiplayer events with rank and badges, finished front end and options, and all music and audio. Missing were legal text, Activision credits, non-English localisation, replay cameras on ten maps, and tutorial FMV.

## Milestone scope

This tribute implements the fullest documented spread — twenty events across twelve circuits including challenge types — with twelve vehicles, all eight power-ups, and the complete race/challenge/fan loop. Audio, multiplayer, garage, upgrades, and badges remain absent.

- 21 events, 17 circuits, 12 vehicles.
- All eight documented power-up types: Barge, Shunt, Bolt,
  Shock, Mine, Repair, Shield, Nitro.
- Classes C / B / A / Supercar with health bars and wrecks.
- Laps, live positions, fan awards, results.

## The remake

`game/` is an original top-down canvas racer — vanilla JS, no
dependencies — implementing the milestone's documented scope.
`tests/smoke.js` runs 20 headless checks under Node.
