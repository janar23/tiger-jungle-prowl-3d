# Handoff — Tiger Jungle Prowl 3D

## Overview
- **Project:** Single-file Three.js 3D jungle action game (`index.html`) using Tailwind CSS (CDN), Three.js r128 (CDN), procedural canvas fur textures, shared GPU geometries/materials for smooth tablet rendering, and synthesized Web Audio API sound effects (no external audio assets).
- **Gameplay:** Progress across **10 distinct themed jungle arenas** with regenerating obstacle layouts, lighting palettes, and collectibles. Starts 1-on-1 in Levels 1–4, introduces packs in Level 5 (2), Level 6 (4), Level 7 (8), Level 8 (10), Level 9 (10 with twin bosses), and culminates in Level 10 (12 tigers including the 2-phase Ancient Apex Boss).

## 10-Level Roster & Mechanics
| Level | Arena Name | Rivals | Special Mechanics |
| --- | --- | --- | --- |
| 1 | Emerald Clearing | 1 Rival (4 HP) | Classic emerald clearing |
| 2 | Sunlit Ruins | 1 Faster Rival (5 HP) | Sunlit stone pillars & mossy boulders |
| 3 | Crimson Boss Clearing | 1 Giant Boss (8 HP) | Boss #1, 1.55x scale, mane crest, aura ring, telegraphed lunge, Boss HUD bar |
| 4 | Misty Canopy | 1 Agile Elite (6 HP) | Fast weaving elite tiger, dense bramble & totems |
| 5 | Twilight Pack Grounds | 2 Rivals (4 HP each) | Multi-tiger pack combat begins |
| 6 | Blood Moon Arena | 1 Giant Boss (9 HP) + 3 Pack (4 HP) = 4 | Boss #2 + pack colosseum ring |
| 7 | Bioluminescent Pack Hunt | 8 Pack (3 HP each) | Balanced pack speed, cleave & pounce focus |
| 8 | Ancient Temple Gauntlet | 10 Pack (3 HP each) | Denser temple ruins + higher healing leaf spawn bias |
| 9 | Storm Peak Complex | 2 Giant Bosses (9 HP) + 8 Pack (3 HP) = 10 | Boss #3, multi-ring temple labyrinth, 6 telegraphed pulsing lightning hazards, Golden Shield & Super-Strike power-ups |
| 10 | Apex Jungle Sanctum | 1 Ancient Apex Boss (14 HP) + 2 Elite Guards (6 HP) + 9 Pack (3 HP) = 12 | Grand Finale, 1.85x armored Apex Boss with Phase 2 Rage (<50% HP) & jumpable shockwave rings, 8 moving/pulsing rune hazards, Shield / Super-Strike / Speed power-ups, Victory Celebration + fireworks |

## Combat, Feedback & Performance Improvements
- **Floating 3D Enemy HP Bars & Top Boss Health Bar:** Every enemy tiger displays a billboarded 3D HP bar above its head; boss levels also display a top HUD Boss Health Bar tracking active Giant/Apex Boss HP and Phase 2 Rage status.
- **Visual Hit Feedback & Fair Multi-Tiger Combat:** Shared hit-flash material on enemy hits, expanding 3D cleave/slam rings on Fight (`F`) and Pounce (`Space`) for multi-target knockback, generous invulnerability frames (`1.0s` on hit, `1.6s` on level spawn), and `+100 HP` or full heal on level advance.
- **Shared Asset Caching:** Geometries, procedural fur textures, and base materials are created once in `initSharedAssets()` and reused across pack tigers, obstacles, medallions, and particles to avoid WebGL memory leaks and keep 8–12 tiger levels smooth on tablets.
- **Responsive Desktop & Tablet Layout:** Top HUD displays `Level X / 10`, `Rivals Left`, Health bar, Medallions, and Best score with clean wrapping; bottom controls preserve the `164×164` circular analog joystick (`flex-shrink: 0`) with multi-touch identifier tracking and >=44px touch targets.

## How to Run & Test Locally
1. From the repository root, start a local HTTP server:
   ```bash
   python3 -m http.server 8000 --bind 127.0.0.1
   ```
2. Open `http://127.0.0.1:8000/index.html` in a modern browser (desktop or tablet).
3. **Syntax check:** Extract the inline `<script>` block and run `node --check` (expects exit code 0).
4. **Built-in self-test:** Runs automatically on page load and can be invoked in DevTools via `tigerGameInstance.runSelfTest()`. Expected result: `true` and PASS badge verifying all 10 levels, boss spawns, hazards, power-ups, fresh layout regeneration, combat, Victory celebration, and reset.

## Current Status
- **Branch:** `main`
- **Repository:** [https://github.com/janar23/tiger-jungle-prowl-3d](https://github.com/janar23/tiger-jungle-prowl-3d)
- **Live Game (GitHub Pages):** [https://janar23.github.io/tiger-jungle-prowl-3d/](https://janar23.github.io/tiger-jungle-prowl-3d/)
