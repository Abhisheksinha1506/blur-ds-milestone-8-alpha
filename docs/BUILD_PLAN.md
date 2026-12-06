# Build Plan — Blur DS — Milestone 8 (Alpha)

## Source material

The the feature-complete alpha archive contains auto-generated
documentation plus (where present) a nested original-documents
zip with the milestone's real paperwork: Game Design Document,
build notes, project plan, risk register, and spreadsheets.

## Milestone facts

Milestone 8 alpha contained all content complete: all 28 circuits, 23 vehicles, 60 race events, 80 challenges, 124 multiplayer events with rank and badges, finished front end and options, and all music and audio. Missing were legal text, Activision credits, non-English localisation, replay cameras on ten maps, and tutorial FMV.

## Approach

No usable game code exists in the archive. Per factory rules
an original fan remake of the documented mechanics was built:

1. Extract gold facts (power-ups, classes, events, goals,
   vehicles, circuits) from the milestone documents.
2. Build `game/` — dependency-free top-down canvas racer:
   Catmull-Rom track builder, arcade physics, pickup
   inventory, eight power-ups, AI field, collisions, laps,
   ranking, fan awards, results.
3. Scope the data to this milestone: 21 events, 17
   circuits, 12 vehicles.
4. `tests/smoke.js` — 20 headless Node checks.
5. Wiki + README document provenance and honest scope.
