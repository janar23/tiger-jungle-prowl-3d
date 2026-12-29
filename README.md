# Tiger Jungle Prowl 3D

A self-contained Three.js 3D browser game built for desktop and tablet play. Guide a golden-striped tiger through **10 unique jungle arenas**, battle escalating shadow-tiger packs and **Giant Boss Tigers**, leap over storm hazards and boss shockwaves, collect power-up medallions, and claim victory as **Jungle Champion**.

## Play Online

- **Live Game (GitHub Pages):** [https://janar23.github.io/tiger-jungle-prowl-3d/](https://janar23.github.io/tiger-jungle-prowl-3d/)
- **Repository:** [https://github.com/janar23/tiger-jungle-prowl-3d](https://github.com/janar23/tiger-jungle-prowl-3d)

## 10-Level Adventure Progression

Every level generates a **fresh jungle layout, lighting atmosphere, and color palette**:

1. **Emerald Clearing** — 1 rival shadow-tiger (4 HP)
2. **Sunlit Ruins** — 1 faster rival tiger (5 HP) among ancient stone ruins
3. **Crimson Boss Clearing (Boss #1)** — 1 Giant Boss Tiger (8 HP, lunge telegraph, glowing crest & aura)
4. **Misty Canopy** — 1 fast agile elite rival tiger (6 HP)
5. **Twilight Pack Grounds** — 2 rival tigers (4 HP each)
6. **Blood Moon Arena (Boss #2)** — 4 tigers total: 1 Giant Boss Tiger (9 HP) + 3 pack tigers (4 HP each)
7. **Bioluminescent Pack Hunt** — 8 pack rival tigers (3 HP each)
8. **Ancient Temple Gauntlet** — 10 pack rival tigers (3 HP each) with denser temple ruins and extra healing leaves
9. **Storm Peak Complex (Boss #3)** — 10 tigers total: 2 Giant Boss Tigers (9 HP each) + 8 pack tigers (3 HP each), multi-ring temple labyrinth, telegraphed pulsing lightning hazard zones, and Golden Shield / Super-Strike Cleave power-ups
10. **Apex Jungle Sanctum (Grand Finale)** — 12 tigers total: 1 Ancient Apex Boss Tiger (14 HP, 2-phase rage mode below 50% HP with jumpable expanding shockwave rings) + 2 Giant Elite Guard Tigers (6 HP each) + 9 pack tigers (3 HP each), moving & pulsing rune hazard zones, Shield / Super-Strike / Speed Shrine power-ups, and a **Jungle Champion** victory celebration with particle fireworks!

## Quick Start

Serve the directory with any local static server and open `index.html` in a browser:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Controls

- **Move:** `WASD` / Arrow keys, or drag the on-screen circular joystick
- **Pounce:** `Space` or **Pounce** button (cleave slam + jump over obstacles, storm hazards, and Apex shockwaves)
- **Fight:** `F` or **Fight** button (rapid lunge + cleave arc)
- **Orbit Camera:** Click-drag or touch-drag on the 3D scene
- **Pause:** `P` / `Esc` or **Pause** button

See [HANDOFF.md](HANDOFF.md) for architecture details, verification notes, and current status.
