# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Classic Tetris in vanilla JavaScript + HTML5 Canvas + CSS. No build step, no dependencies, no package.json, no tests.

## Running

Open `index.html` directly, or serve statically:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Architecture

Three files cooperate: `index.html` (DOM + two `<canvas>`), `style.css` (dark/retro theme), `game.js` (all logic, ~300 lines, IIFE-free top-level script run on load).

`game.js` holds all state in module-level `let` vars (`board`, `current`, `next`, `score`, `lines`, `level`, etc.) — no classes, no state object. `init()` resets everything and starts the `requestAnimationFrame` loop.

Key data model:
- **Board**: `ROWS × COLS` (20 × 10) matrix; each cell is `0` (empty) or a color index `1–7`.
- **Pieces** (`PIECES[1..7]`): square matrices. `COLORS` is indexed in parallel (index = piece type = cell value). Index 0 is `null` in both arrays.
- **Rotation** (`rotateCW`): transpose + reverse rows. `tryRotate` attempts wall kicks at offsets `[0,-1,1,-2,2]`.
- **Collision** (`collide(shape, x, y)`): single source of truth for bounds + overlap; every move/rotate/drop checks it before committing.

Game loop: `loop(ts)` accumulates `dt` into `dropAccum`; when `>= dropInterval` the piece drops one row or `lockPiece()` fires (merge → clearLines → spawn). `spawn()` calling `collide` on the fresh piece is the game-over trigger.

Scoring/level: `LINE_SCORES = [0,100,300,500,800]` × level; level rises every 10 lines; `dropInterval = max(100, 1000 - (level-1)*90)` ms.

## Coupling to watch

`COLS`, `ROWS`, `BLOCK` in `game.js` must stay in sync with the `<canvas id="board">` `width`/`height` in `index.html` (`width = COLS*BLOCK`, `height = ROWS*BLOCK`). Changing one without the other breaks rendering.

UI strings (overlay, README) are in Spanish; keep new user-facing text consistent.
