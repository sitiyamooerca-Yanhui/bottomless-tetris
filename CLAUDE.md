# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"无底俄罗斯方块" (Bottomless Tetris) — a browser-based Tetris variant where pieces fall endlessly with no floor. The entire game is a single `index.html` file with embedded CSS and JavaScript. No build tools, no dependencies, no package manager.

## How to Run

Open `index.html` in a browser. That's it — no server, no build step required.

## Architecture

Everything lives in `index.html` as a single IIFE:

- **Grid**: 10 columns × 12 rows, 24px cells, rendered on an HTML5 Canvas
- **Game loop**: `setInterval(drop, 500)` after a 1.5s initial delay
- **Piece**: Currently only a single J-piece (`[[1,0,0],[1,1,1]]`); no rotation, no stacking, no line clearing
- **Rendering**: Two canvases — main game board (`tetris-canvas`) and next-piece preview (`tetris-next-canvas`)
- **Controls**: Arrow keys / A-D for desktop; touch buttons auto-shown on mobile via `@media (hover: none)`
- **State**: Minimal — `pRow`, `pCol` for position; `playing` and `done` flags; one `timer` handle

## Theme

Retro pixel aesthetic using "Press Start 2P" Google Font. Neon pink palette: primary `#e84393`, dark `#c23476`, purple accent `#a02060`, background `#0a0a0a`.

## Known Issues

- `index .html` (with space in filename) is a duplicate of `index.html` and appears unintentional.
- The game is a skeleton — no piece variety, no rotation, no collision with placed blocks, no scoring logic, no line clearing.
