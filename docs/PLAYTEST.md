# Playtest Notes — Blur DS — Milestone 8 (Alpha)

## Verified (headless)

`node game/tests/smoke.js` — 20/20 PASS: data completeness
(21 events, 17 tracks, 12 cars, 8 power-ups),
track construction, title->select->race->results lifecycle,
player physics, pickups, every power-up firing, collisions,
AI driving, and an 18,000-frame stability run.

## Manual play notes

- Open `game/index.html`; Enter advances menus, arrows
  select, Enter confirms, Escape backs out.
- Throttle/steer/brake with arrows or WASD; Space/X/J fires
  the most recently collected power-up (inventory holds 2).
- Off-track driving slows the car; nitro grants speed +
  brief invulnerability; shield blocks two hits then expires;
  mines arm after 0.5 s.
- Race ends when the player completes the event's laps (or
  after a 300 s timeout); results show position, time, fans.

## Milestone context

Milestone 8 alpha contained all content complete: all 28 circuits, 23 vehicles, 60 race events, 80 challenges, 124 multiplayer events with rank and badges, finished front end and options, and all music and audio. Missing were legal text, Activision credits, non-English localisation, replay cameras on ten maps, and tutorial FMV.
