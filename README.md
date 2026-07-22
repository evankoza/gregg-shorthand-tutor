# Gregg Shorthand Tutor

A single-file webapp that turns mouse / trackpad motion into Gregg shorthand practice.

- **Pointer Lock** hides the cursor and captures raw motion inside the pad, so movement becomes fluid "ink."
- **The motion is the letter** — no clicking. You just make the shape of a stroke and it's recognized by shape + size, independent of where it is. Every motion starts from the pad center in virtual space, and after each letter the pad recenters, so you practice the gestures in place and never have to reposition the mouse.
- Pause ~½s (stop moving) and the stroke is finalized — Gregg letters are single fluid motions, so a pause = end of letter.
- The stroke is matched against a Gregg Simplified consonant + vowel template set.
- The alphabet chart is drawn at one shared scale, so relative length reads true (g ≈ 2× k, m > n, big-circle a vs small e).
- The pad shows a **dotted grid, a center baseline, and a start marker** so you can see where a stroke begins and how big it should be. **Scroll (or `+`/`−`) to zoom** the grid to a comfortable writing size — recognition scales its size reference with the zoom, so letters are recognized the same at any size.

## Three modes
- **Freeform** — draw anything; it shows the recognized shorthand large, the English letter faint below, a confidence score, and ranked alternates.
- **Words** — shows an English word large with its Gregg spelling (to scale) below. You write it one letter at a time; the current letter is highlighted and a faint guide is shown on the pad. It only advances after you write that letter correctly — including the right *length* (writing the long partner when the short one is expected is rejected with a "too long / too short" hint), and drawing a stroke backwards is called out. Finish the word, then it auto-advances to the next.
- **Challenge** — a MonkeyType-style timed test. A flowing line of random words (past / current / upcoming all visible); you write straight through **without stopping on mistakes**. When you finish you get a results card: **wpm**, accuracy, time, letters/min, and a per-word breakdown. Each letter shows **your actual stroke overlaid on the ideal glyph** (ideal in faint gray, your motion in green if correct / red if wrong, aligned in the recognizer's normalized frame) so you can compare your handwriting. Options: **Hide Gregg hint** (hides the under-word glyphs *and* the pad guide for a pure recall test) and test **Length** (8 / 12 / 20 words). Registration is snappier here (shorter pause to finish a letter) so it flows.

## Sizing
Use the **size − / +** buttons (or scroll / `+` `−` over the pad) to set how large you write. The grid, guides, and the recognizer's size sense all scale together, so recognition is identical at any size.

## Run it
Pointer Lock requires a secure context, so open it over `localhost` (not `file://`):

```
cd C:\greg-shorthand-tutor
python -m http.server 8731
```
Then visit http://localhost:8731/index.html and click **Start writing ▶**.

- `Esc` releases the pointer lock. `Space` clears the current stroke. If Pointer Lock is unavailable, click-and-drag on the pad still works as a fallback.

## Tuning the shapes
Every glyph is one editable entry in the `GLYPHS` table in `index.html` — defined by curve direction, slant, and relative length. What you see in the chart is exactly what the recognizer matches against, so edit a `pts:` builder (`line` / `arc` / `circle`) to correct any shape.

## Known limitation
A single isolated stroke has no size reference, so pure length pairs (k/g, n/m, a/e) are ambiguous in Freeform — the app surfaces both via ranked alternates. Drill mode resolves this because it scores against a fixed-size on-screen guide, which is the right way to practice Gregg proportion.
