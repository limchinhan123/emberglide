# Emberglide

**A twilight river glide. Follow the fireflies home.**

You are a baby sugar glider on a glowing river at dusk. Steer through the canopy, catch fireflies to keep your glow alive, ride waterfall updrafts, and follow the lantern-lit course home to the Great Lantern Tree at the end of the river.

**▶ Play now: https://167.235.61.72.nip.io/emberglide/** — no install, no assets to load. Works best on a phone: tilt to steer. Desktop: A/D steer, W/S climb and dive.

## Screenshots

| | |
|---|---|
| **Start** — the twilight canopy awaits | **Waterfall** — glowing falls with updrafts |
| ![Start](assets/start.png) | ![Waterfall](assets/waterfall.png) |
| **Mid-flight** — fireflies light the way | **Payoff** — home, the Great Lantern Tree |
| ![Gameplay](assets/gameplay.png) | ![End panel](assets/payoff-panel.png) |

## What's in the river

- **A single-file Three.js 0.164.1 game.** Everything — scene, physics, audio, UI — is one HTML file. No assets, no build step, no server logic.
- **Procedural audio.** Ambient music, wind that swells with speed, whoosh on updrafts, checkpoint chimes, a rising sparkle twinkle when you catch a firefly, splash, bonk, and win/lose jingles. All synthesized in-browser. M toggles music.
- **Tilt controls on mobile** (gyro), keyboard + touch on desktop.
- **Deterministic course.** Seeded random streams mean every run flies the same river, so score is a fair test of skill, not luck.
- **10 glowing waterfalls** on alternating banks, each with an updraft and soft mist.
- **800+ fireflies** — collectible chains and ambient drifts — plus checkpoint lanterns every 60 units.
- **A real ending.** Glide into the Great Lantern Tree clearing: a burst of ~55 warm sparks erupts and the HOME panel lands. The tree glows on the horizon the whole way down, so the journey always has a destination.
- **Clock-driven physics.** Movement is time-based, so the game plays identically at any frame rate.
- ACES tone mapping, mobile-first cameras (portrait and landscape), pure-primitive art style.

## Controls

| Input | Action |
|---|---|
| Tilt up / W | Climb |
| Tilt down / S | Dive |
| A / D | Steer left / right |
| R | Restart |
| M | Music on/off |
| P | Pause / resume (also the PAUSE button) |

## How it's built, and what the build taught me

- **One file is a deployment.** Deploys are `cp` + md5 + HTTP-check. One artifact, atomic, verifiable. No bundle drift.
- **Deterministic streams per feature batch.** The course uses one seeded RNG, the canopy another, waterfalls a fourth. Adding features can't shift the course a pixel, and QA baselines stay comparable run to run.
- **Speed-independence has a QA discipline.** A `?fast=N` debug multiplier exists for headless testing — but only `?fast=32` reproduces real play exactly. Fast-forwarding breaks fly counts; the baseline is the baseline.
- **Module scope blocks `eval`.** Debug hooks must be explicit `window.*` globals in a debug copy, and are stripped before deploy. No `eval`, no surprises.
- **Balance-fair by construction.** A no-input "drone" run finishes clean with all hearts; steering is rewarded with more fireflies. Fairness is a property you test, not a wish.
- **The vision model can't see the waterfalls.** Translucent blue-white sheets at dusk read as light pillars to every vision pass — pixel analysis and geometry checks beat eyeballing screenshots.

## Tech

Three.js 0.164.1 (ES modules via jsdelivr) · Web Audio API · single HTML file · nginx-hosted
