# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file Pomodoro timer (`index.html`). No build step, no dependencies — open directly in a browser.

- `open index.html`

## Architecture

Vanilla JS, CSS, HTML in one file. All state is module-scoped globals — no framework.

- **CSS variables** (`:root`) control the dark theme colors. Each mode (pomodoro/short/long) has an accent color.
- **Timer engine**: `setInterval` at 1s granularity drives `tick()` → `updateDisplay()` → `updateRing()`. `complete()` triggers auto mode-switch.
- **Progress ring**: SVG `<circle>` with `stroke-dasharray = circumference (779.1)` and `stroke-dashoffset` scaled to `timeLeft/totalTime`. Rotated -90deg to start at 12 o'clock.
- **Audio**: Web Audio API oscillator (sine wave, ascending/descending arpeggio) — no audio files needed.
- **Notifications**: `Notification` API, permission requested on first load.
- **Session tracking**: array of completed mode strings, rendered as 4 dots. After every 4th pomodoro → long break instead of short break. Long break clears session counter.

## Modes

| Mode | Duration | Accent |
|------|----------|--------|
| `pomodoro` | 25 min | red `#e85d5d` |
| `short` | 5 min | green `#4caf84` |
| `long` | 15 min | blue `#5b9bd5` |

## SSH to GitHub

This machine uses port 443 (`ssh.github.com`) for GitHub SSH because port 22 is blocked. Config is in `~/.ssh/config`.
