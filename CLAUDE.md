# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of single-file, zero-dependency browser games. Each game is a self-contained HTML file — open directly in any browser, no server or build step needed.

## Running

```bash
open tictactoe.html   # Tic Tac Toe
open shooter.html     # Neon Shooter
```

## Git & GitHub

Remote: https://github.com/LbbbbbY/browser-games

**After every meaningful change, commit and push immediately.** Never leave completed work uncommitted. This ensures we can always revert to a working state.

Use conventional commit style:
- `feat:` — new feature or behaviour
- `fix:` — bug fix
- `refactor:` — restructuring without behaviour change
- `docs:` — documentation only

```bash
git add <file>
git commit -m "feat: description"
git push
```

`gh` CLI is at `/opt/homebrew/bin/gh` (not in PATH by default).

## Architecture

### Conventions across all games
- **Single file** — HTML + CSS + JS in one `.html` file, no external dependencies.
- **Canvas rendering** — games use `<canvas>` with `requestAnimationFrame` loops.
- **Overlay screens** — menus, game-over, and level-complete screens are absolutely-positioned `<div>` overlays toggled with `.hidden`.
- **No localStorage** — all state is session-only.

### tictactoe.html
- Board: 9-element `cells[]` array; win detection checks 8 combos in `WINS` constant.
- Functions: `init`, `handleClick`, `checkWin`, `updateScores`.

### shooter.html
- **Game states:** `MENU → PLAYING → LEVEL_COMPLETE → GAME_OVER → WIN`
- **Entity arrays:** `enemies[]`, `pBullets[]`, `eBullets[]`, `particles[]` — filtered each frame to remove dead entries.
- **Enemy types:** `chaser` (circle, charges player), `orbiter` (triangle, circles player), `boss` (diamond, spread shot). Config in `ENEMY_DEF` object.
- **Level config:** `LEVELS[]` array — each entry lists enemy types and counts. Speed and fire rate scale with `levelIdx`.
- **Collision:** circle-circle via `collide(a, b)` helper; resolves player bullets vs enemies, enemy bullets vs player, and enemy body contact.
- **Key functions:** `update(dt)`, `render()`, `spawnLevel(idx)`, `checkCollisions()`, `advanceLevel()`.
