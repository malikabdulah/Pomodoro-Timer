# Focus — Pomodoro Timer

A single-screen Pomodoro timer with daily session history. Configurable focus and break durations, audible chimes, auto-cycling, and history that persists across reloads but resets each day.

---

## How to run

**Option 1 — just open the file (no install needed)**

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Any modern browser (Chrome, Firefox, Safari, Edge) will work. No build step, no dependencies.

**Option 2 — local HTTP server (recommended for Web Audio API on some browsers)**

```bash
npx serve .
# → http://localhost:3000
```

Requires Node.js ≥ 14. If `npx` isn't available, `python3 -m http.server 3000` works too.

---

## Features

- Configurable focus (1–90 min) and break (1–30 min) durations
- Start / Pause / Resume / Reset controls
- Keyboard shortcuts: `Space` to start/pause, `R` to reset
- Circular progress ring with ambient glow while running
- Full color shift between Focus (amber) and Break (teal) modes
- Web Audio API chimes on cycle completion (no audio files)
- Auto-transition between focus and break
- Today's completed sessions shown below the timer
- History survives page reload; auto-clears on a new calendar day
- Settings persisted to `localStorage`

---

## Stack

Vanilla HTML/CSS/JS — single file, zero dependencies, no build tooling.

See `ANSWERS.md` for design rationale.
