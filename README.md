# Emberglide

A baby sugar glider follows a trail of fireflies home through a twilight jungle canopy.

Built with Three.js as a single-file, mobile-first game. Part of a series comparing what different model tiers can build in one sitting: this one is the **deepseek v4 flash max** take on the genre (sibling project: [orbit-runner](https://github.com/limchinhan123/orbit-runner)).

![Gameplay](gameplay.png)

## Play it

**Live:** https://167.235.61.72.nip.io/emberglide/

Open on your phone for the full experience.

## Controls

| Device | Control |
|---|---|
| Phone (gyroscope) | Tilt to steer — the glider follows your phone |
| Phone (fallback) | Drag anywhere to steer |
| Keyboard | `A` / `D` steer · `W` climb · `S` dive · arrows work too |

## How to play

- **Follow the fireflies.** Each one you catch refills your glow.
- **Glow is your fuel.** When it empties, you stall and fall toward the river.
- **Ride the waterfall updrafts** to climb for free.
- **Beware branches** — hitting one knocks the light out of you.
- **Lantern posts** mark checkpoints. Reach the Lantern Tree to win.
- Three hearts. The river is cold, and it only takes three dips.

## Scoring

- **+10** per firefly
- **+100** per heart remaining
- **+1** per 10 units of distance flown
- Total = flies × 10 + distance + hearts × 100

## Tech

- Single `index.html`, zero dependencies beyond Three.js 0.164.1 (imported from jsdelivr)
- ACES tone mapping, soft shadow pass, bloom-free glow built from sprites and additive materials
- Procedural audio (WebAudio): wind, chimes, splashes, wing flutter — no audio files
- Procedural world: seeded `mulberry32` RNG, deterministic course every run
- Device orientation (gyroscope) with touch and keyboard fallbacks, portrait and landscape camera branches
- `?fast=N` query param multiplies the physics substep count for testing/QA at high speed

## Run locally

```bash
python3 -m http.server 8787
# open http://localhost:8787/emberglide/  (or serve the folder directly)
```

## The course

20 firefly chains at 60-unit intervals along a 1230-unit gliding river canyon, wrapped in fog, foliage, waterfalls and lantern-light. The world is deterministic: seed `20260802`.
