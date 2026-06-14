# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

Open the file directly in a browser:
```
open tictactoe.html
```

No build step, no dependencies, no server needed — it's a single self-contained HTML file.

## Architecture

Everything lives in `tictactoe.html` as one file with three sections:

- **HTML** — a 3×3 grid of `.cell` divs, a scoreboard, and two buttons
- **CSS** — all styling is inline in `<style>`; colors are defined as raw hex values (no CSS variables), so theme changes require a find-and-replace across the stylesheet
- **JavaScript** — a single `<script>` block at the bottom manages all game logic:
  - `board` — flat 9-element array representing the grid (`null`, `'X'`, or `'O'`)
  - `checkWinner()` — tests all 8 win lines defined in the `WINS` constant
  - `minimax()` — recursive minimax for the unbeatable AI (plays as `'O'`)
  - `place(i)` — the single write path; updates `board`, the DOM, and triggers AI if enabled
  - `init()` — resets all state and restarts the game

## GitHub Workflow

After every change to any file, always commit and push to GitHub automatically — no need to be asked. Use a descriptive commit message.

## Branching Convention

`main` holds the production theme. Theme variants (e.g. `blue-theme`) are developed on separate branches and merged via PR after review.
