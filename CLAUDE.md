# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file, zero-dependency web app — a browser-based Tic Tac Toe game.

- **`tictactoe.html`** — the entire app: HTML structure, CSS styles, and JavaScript game logic in one file.

## Running

Open `tictactoe.html` directly in any browser (no server needed):

```bash
open tictactoe.html
```

## Architecture

Everything lives in `tictactoe.html`:

- **Board state** — a 9-element array (`cells[]`) representing the grid.
- **Game logic** — `handleClick`, `checkWin`, `init` functions handle moves, win detection, and resets.
- **Win detection** — checks all 8 winning combinations defined in the `WINS` constant.
- **Score tracking** — persisted in a `scores` object (`X`, `O`, `D`) for the current session only (no localStorage).
