# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A browser-based Tic Tac Toe game delivered as a single self-contained HTML file (`tictactoe.html`). No build tools, package managers, or external dependencies — everything (HTML, CSS, JS) lives in one file.

## Running the Game

Open `tictactoe.html` directly in any browser:

```bash
# Windows
start tictactoe.html
```

There is no dev server, no build step, and no install step.

## Architecture

All code is in `tictactoe.html`, structured in three sections:

- **HTML** — 3×3 board grid (`div.cell` elements with `data-i` index attributes), scoreboard, mode toggle buttons, and a status line.
- **CSS** (`<style>`) — Dark theme layout; `.win` class highlights winning cells; `.taken` prevents hover effects on filled cells.
- **JavaScript** (`<script>`) — Flat, state-driven logic:
  - `board[]` — 9-element array (`null | 'X' | 'O'`) is the single source of truth.
  - `makeMove(i)` — writes to `board`, calls `renderBoard()`, checks `checkWin()`, and hands off to the AI if in `'ai'` mode.
  - `bestMove()` — deterministic AI: win > block > center > corner > any.
  - `renderBoard()` — full re-render from `board[]` on every move.
  - `scores` object persists across rounds; `resetGame()` clears the board but not scores.

## Workflow

- After every prompt that changes files, commit and push to `origin/master` automatically.
- Commit messages should describe **what changed and why**, not just what files were touched.
