# Handoff — Tiger Jungle Prowl 3D

## Overview
- **Project:** Single-file Three.js 3D jungle action game (`index.html`) using Tailwind CSS (CDN), Three.js r128 (CDN), procedural canvas fur textures, and synthesized Web Audio API sound effects (no external audio assets).
- **Gameplay:** Explore a circular jungle clearing with 24 varied obstacles (stone obelisks, mossy boulders, bramble thickets, spirit rune totems) and 18 collectibles (Golden Sun Medallions, Emerald Spirit Leaves, Ruby Fury Gems, Sapphire Chill Orbs). Defeat rival shadow-tigers via Pounce/Fight strikes to advance levels while keeping Health (250 max) above zero.

## How to Run & Test Locally
1. From this project directory, start a local HTTP server:
   ```bash
   python3 -m http.server 8000 --bind 127.0.0.1
   ```
2. Open `http://127.0.0.1:8000/index.html` in a modern browser (desktop or tablet).
3. **Syntax check:** Extract the inline `<script>` block and run `node --check` (expects exit code 0).
4. **Built-in self-test:** Runs automatically on page load and can also be invoked in DevTools via `tigerGameInstance.runSelfTest()`. Expected result: `true` and badge text `Self-Test PASS: Start, Move, Pounce, Fight & Reset verified`.

## Fixes Applied from Email HTML
1. **Unwrapped Gmail line breaks & formatting cleanup:** Verified clean URLs (`tailwindcss`, `three.min.js`, Google Fonts), CSS rules, HTML attributes, and JS expressions; fixed 1-space indentation artifacts on the `btn-restart-top` and `btn-restart-pause` listeners and removed a duplicated combat comment in `updateStalkerTiger()`.
2. **Fixed truncated/duplicated cooldowns block in `TigerJungleGame.update()`:** Removed the truncated legacy `// Cooldowns & spirit drain` / `if (this.spirit <= 0) { this.triggerGameOver(` syntax-breaking fragment and kept the single clean `// Cooldowns` block matching the Health-based combat design (no passive time drain).
3. **Fixed truncated/duplicated obstacle collision block in `TigerJungleGame.update()`:** Removed the unclosed legacy `if (this.invulnTimer <= 0) { ...` damage block and duplicate `pushDist`/`nx`/`nz` `const` declarations left above `// Push tiger out smoothly without draining health`.
4. **Responsive layout & touch-control improvements:**
   - Grouped top HUD, `#status-toast`, and `#self-test-badge` inside a top flex wrapper so status banners no longer float over the center 3D tiger.
   - Added `flex-shrink: 0` to `.joystick-circle`, `flex-wrap` on the top HUD stat row, and `hidden lg:block` on the desktop keyboard hint so the joystick remains a true 164×164 circle without squishing on tablet portrait viewports (`768x1024`).
   - Added touch-identifier tracking (`joystickTouchId`) and non-passive `touchmove` handling on the joystick for reliable multi-touch steering while tapping Pounce/Fight on tablets.
   - Added `KeyF` desktop shortcut for Fight and exposed `window.tigerGameInstance` for inspection/testing.

## Verification Summary
- `node --check` on extracted `<script>`: **0 errors**.
- Real browser testing (desktop `1280x800` and tablet portrait `768x1024`):
  - Zero console errors and zero uncaught page errors (only Tailwind CDN's standard dev warning).
  - Three.js WebGL scene, articulated striped tiger, rival shadow-tiger, obstacles, fireflies, and collectibles render properly.
  - `tigerGameInstance.runSelfTest()` returns `true` (`Self-Test PASS: Start, Move, Pounce, Fight & Reset verified`).
  - Verified Start screen -> Enter the Jungle -> keyboard & mouse/touch joystick movement -> Pounce & Fight combat + Level 2 progression -> Pause/Resume -> Restart -> Game Over (`BITTEN BY A RIVAL TIGER`) -> Prowl Again.

## Current Status & Next Steps
- **Status:** Published on GitHub (`main` branch) with GitHub Pages enabled from `main` (`/`).
  - **Repository:** [https://github.com/janar23/tiger-jungle-prowl-3d](https://github.com/janar23/tiger-jungle-prowl-3d)
  - **Live Game (GitHub Pages):** [https://janar23.github.io/tiger-jungle-prowl-3d/](https://janar23.github.io/tiger-jungle-prowl-3d/)
- **Next Steps:**
  - Optional future polish: bundle Tailwind CSS locally (to remove the CDN dev warning), add an on-screen visual hit flash or HP bar above rival shadow-tigers, and align the start modal copy with the Health + Fight mechanics.
