# Mandala Generator — Issues

Source: docs/mandala-generator/index.html

## 1. App completely broken on load — `resize()` runs before `let strokes` is declared (TDZ ReferenceError)
- **Location:** index.html:156 (`resize()` called at top level) vs. state declarations at index.html:157-184.
- **Problem:** `resize()` calls `redraw()` (line 153), which iterates `strokes` (line 279). `strokes` is declared only at line 183 via `let`, so the call throws `ReferenceError: Cannot access 'strokes' before initialization`. The whole rest of the script — state vars, event listeners, undo/clear/save handlers — never executes, so nothing works.
- **Fix:** Move the initial `resize()`/`redraw()` call to the end of the script (after all declarations), and make `redraw()` safe regardless.

## 2. `drawStroke` calls undefined functions `cx2()` / `cy2()`
- **Location:** index.html:248-249 (inside `drawStroke`).
- **Problem:** `ctx2` is the canvas-rendering context parameter, not a center function. `cx()`/`cy()` are the correct helpers. Throws `TypeError: cx2 is not a function` on every stroke draw — any stroke attempt crashes.
- **Fix:** Use `cx()`/`cy()`.

## 3. Dots are drawn at wrong coordinates — `drawDot` called with `(0, 0)` center instead of `(cx(), cy())`
- **Location:** index.html:263-265.
- **Problem:** `drawDot(ctx2, 0, 0, ax, ay, ...)` draws dots at canvas position `(ax, ay)` instead of `(cx() + ax, cy() + ay)`, so endpoint dots render far off-center (or off-canvas).
- **Fix:** Pass `cx()` and `cy()` as the center arguments.

## 4. Endpoint rotation math is wrong in `drawStroke`
- **Location:** index.html:262 (`const ay2 = a2.dx * sin + a2.dy * sin;`)
- **Problem:** `ay` should be `dx * sin + dy * cos`; using `sin` for both axes produces incorrect reflection across the tilted axis.
- **Fix:** `const ay2 = a2.dx * sin + a2.dy * cos;`

## 5. Changing the symmetry slider does not redraw
- **Location:** index.html:171-174
- **Problem:** `symmetry` updates but `redraw()` is never called, so existing strokes keep their old symmetry until the next drawn stroke.
- **Fix:** Call `redraw()` on input.

## 6. Canvas can be sized negative on small viewports
- **Location:** index.html:148 (`const s = Math.min(window.innerWidth - 24, 560, window.innerHeight - 220);`)
- **Problem:** `window.innerHeight - 220` can be negative, producing `canvas.width = -N` (throws / zero-size canvas).
- **Fix:** Clamp with `Math.max(160, ...)`.

## 7. No minimum distance between sampled points in `moveStroke`
- **Location:** index.html:309-315
- **Problem:** Every mousemove pushes a point (typically dozens per second), ballooning `pts` and redraw cost.
- **Fix:** Ignore points closer than ~3px to the previous point.

## 8. `clear`/`undo` while drawing
- **Location:** index.html:335-345
- **Problem:** Not a correctness bug, but `clear` doesn't discard `currentStroke` and `undo` doesn't cancel an in-progress stroke, so state can desync visually.
- **Fix:** Cancel `currentStroke` in both handlers and redraw.

## 9. Touch vs mouse duplicate stroke
- **Location:** index.html:325-333
- **Problem:** On touch devices with emulated mouse events, `touchstart` and a synthetic `mousedown` can both start a stroke; the `e.preventDefault()` in `touchstart` guards this but mouse events can still fire after `touchend` (e.g. mousedown on touch-capable devices).
- **Fix:** Guard `startStroke` with a simple flag / ignore mouse events within ~500ms of a touch event.
