# ANSWERS.md

---

## 1. How to run

```bash
open index.html   # macOS — or drag the file into any browser
```

No install required. For a proper HTTP server (fixes Web Audio autoplay on some browsers):

```bash
npx serve .
# → http://localhost:3000
```

Requires Node.js ≥ 14. `python3 -m http.server 3000` also works.

---

## 2. Stack & design choices

**Stack:** Vanilla HTML/CSS/JS in a single file — no framework, no build step.

The task is a self-contained, stateful UI: one timer, one list, a handful of inputs. Adding React or Vue would introduce a build pipeline and abstractions that serve developers, not users. Vanilla JS here is strictly less code to maintain and opens instantly in any browser by double-click. The state machine is small enough that a plain object + a `render()` function is simpler than a hook-based component tree.

**Visual decision 1 — The ring is the primary interface, not decoration.**

The circular progress arc is sized to `min(272px, 72vw)` and vertically dominates the screen, sitting above the controls. The countdown numbers live inside it. This was deliberate: at a glance, across the room, you can read the ring's fill level faster than you can read "18:44". The spatial representation of time (how much arc is left) communicates at a lower cognitive load than numerals alone. The numbers are still large and readable (Playfair Display at ~4rem) for precision, but the ring handles the "roughly how much time" question before you even focus on the text.

**Visual decision 2 — A full-palette color shift between modes, not just a label change.**

When the timer transitions from Focus to Break, `--accent` switches from warm amber (`#e8a430`) to cool teal (`#5bbfaa`) and every element that uses `--accent` — the ring stroke, its glow, the mode badge border, the primary button background — shifts together via CSS custom-property inheritance and a `0.55s` transition. The body receives a `.break-mode` class and the change propagates to the entire color system.

The reason: a small text badge that says "Break" is easy to miss. A full ambient color shift is impossible to miss. When you glance up from your work during a break, the screen's warm amber is gone; the cool teal signals rest without requiring you to read anything. It makes the app feel alive rather than static.

---

## 3. Responsive & accessibility

**Responsive behavior:**

On a 360 px phone: the ring scales to `72vw` (≈ 259 px), the typography steps down via `clamp()`, and the controls stay in a single row with comfortable tap targets (46 px tall primary button). The settings grid uses two equal columns that fit at any width above 280 px. Padding shrinks from `2rem 1.5rem` to `1.5rem 1rem`. Nothing wraps or overflows.

On a 1440 px laptop: the ring expands to 300 px (capped), centered within a `max-width: 460px` container so the layout doesn't balloon into an unreadable wide spread. The session history is in comfortable reading width.

**Accessibility — what I handled:**

Keyboard navigation: `Space` starts/pauses and `R` resets (guarded so they don't fire when a button already has focus, to avoid double-triggering). All interactive elements are reachable by Tab. The start/pause button has a dynamic `aria-label` ("Start timer" / "Pause timer" / "Resume timer") so a screen reader announces the current action, not just the visible label. The mode badge uses `aria-live="polite"` and `aria-atomic="true"` so VoiceOver/NVDA announces mode changes without interrupting speech. Settings steppers have explicit `aria-label` attributes on the +/− buttons ("Increase focus duration") rather than relying on the "+" glyph.

Color contrast: foreground text `#f2e8d4` on background `#121110` is approximately 14:1 (well above WCAG AA 4.5:1 and AA large-text 3:1). The accent amber `#e8a430` on dark background is ≈ 8:1.

**Accessibility — what I knowingly skipped:**

I did not add an `aria-live` announcement for the countdown tick. A screen reader user could navigate to the timer display to hear it, but I deliberately did not auto-announce every second — that would be unusable, interrupting every second of a screen reader session. The right solution would be announcing only at natural intervals (every 5 minutes, at 1 minute remaining, at 30 seconds) using a debounced region, but I skipped that to avoid getting the interval logic wrong and shipping something worse than silence. The current behavior is: silent during countdown, the mode badge announces on phase change.

---

## 4. AI usage

I used Claude (claude.ai) throughout this build.

**What I asked and what it gave me:**

- Initial scaffold: asked for a vanilla JS Pomodoro timer with a circular SVG progress ring. It gave me a working implementation with state management, a `render()` function, and localStorage persistence.

- Web Audio chimes: asked for a pleasant completion sound using only the Web Audio API (no files). It produced an ascending C-major arpeggio (C5→E5→G5→C6) for focus end and a descending phrase for break end using `OscillatorNode` + `GainNode` with exponential ramp-to-zero.

- CSS grain texture: asked for a subtle film grain overlay without an image file. It gave me an SVG `feTurbulence` filter inlined as a data URI on a `::after` pseudo-element.

**One specific change I made:**

The AI initially set the ring progress transition to:

```css
.ring-progress {
  transition: stroke-dashoffset 0.5s ease;
}
```

This caused two problems. First, `0.5s ease` on a 1-second tick looked laggy — the ring never fully caught up before the next tick fired, causing a visible stutter. Second, when the user pauses and then resumes, the ring would animate from its CSS-interpolated mid-position back to the actual value, creating a brief backward crawl.

I changed it to two states:

```css
/* while running: sync exactly with tick interval */
.ring-progress {
  transition: stroke-dashoffset 1s linear, ...;
}

/* while paused/idle: snap immediately, no drift */
.ring-progress.snap {
  transition: stroke-dashoffset 0.25s ease, ...;
}
```

The `.snap` class is toggled on when status is not `'running'`. With `1s linear` during running, each tick sets the new offset and the ring smoothly travels for exactly one second to meet the next tick. With `0.25s ease` on snap, pausing locks the ring in place quickly without a long glide. This made the ring feel like a physical dial rather than a lagging progress bar.

---

## 5. Honest gap

The settings panel disables the +/− steppers while the timer is running, which is correct behavior (changing durations mid-session would break the ring math). But it doesn't communicate *why* they're disabled — the controls just go dim. A first-time user will reasonably wonder if something is broken.

With another day I'd add a tooltip or a small inline message that appears on hover/tap of a disabled stepper: "Reset the timer to change durations." The `settingsNote` element for this is already in the HTML (hidden), just not yet wired to a pointer event on the disabled inputs. That's a 15-minute fix I left on the table.

I'd also add per-minute announcements for screen reader users (e.g., announcing "10 minutes remaining" through a debounced aria-live region) — the current silence-during-countdown is acceptable but not ideal.
