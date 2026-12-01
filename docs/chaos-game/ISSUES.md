# Chaos Game — Issues

## Functional / logic

1. **No Start button** — the game can never begin. `start()` is defined but never called; `step()` only runs after a pause-resume. Users see a static polygon with no way to draw anything.
2. **start() wipes the vertex decoration** — `drawVertices()` draws the polygon outline and vertex dots, then `ctx.fillStyle='#000'; ctx.fillRect(...)` paints over the whole canvas, erasing them. Points are drawn against a black background with no polygon reference.
3. **Click-to-set starting point is overwritten** — clicking the canvas sets `current`, but `start()` unconditionally resets `current = {x: W/2, y: W/2}`, discarding the chosen seed.
4. **"Hue: Vertex" color mode is wrong** — vertex index is derived from total point count (`Math.floor((i / totalSteps) * vertices.length) % vertices.length`), not from the actual vertex chosen for each point. It also ignores which vertex was picked per iteration.
5. **Pause button when not running** — clicking Pause with the game stopped toggles `paused=true` (text flips to "Resume"), leaving the UI in a misleading state; step() then returns immediately because `running` is false.
6. **Canvas state lost on resize / mid-run** — `resize()` clears the canvas; if the window is resized mid-run, previously drawn points vanish and no redraw happens. Points are not stored, so they cannot be re-rendered.
7. **Speed/jump/step sliders only read at start** — mid-run changes do not take effect (speed slider has no handler).
8. **Color button labels** — label says "Cyan" but mode 2 is hard-coded `#00e5ff` regardless of any other choice; minor cosmetic issue, low priority.
9. **Stats show 0 / 50,000 before start but `totalSteps` is only applied at start** — changing the steps slider then clicking Reset leaves stats showing the slider value while `totalSteps` still holds the old value (stats use `totalSteps`, but reset doesn't re-read it).

## Minor

10. Points drawn as 1px rects — fine on desktop but blocky on high-DPI; consider storing point data.
11. `size` rounding: `Math.floor(maxW / 50) * 50` can be very small on tiny windows (may be 0 if innerWidth < 70) — add a lower bound.

## Resolution (all fixed in index.html)
1. Added a Start button; game now begins on Start (Start/Pause/Reset/Color flow).
2. Background is drawn once in drawBackground(); start() redraws and never paints over the outline.
3. start() no longer resets the seed point — clicking the canvas sets the starting point, preserved across Start.
4. Color mode 1 now uses the actual vertex index (`vi`) stored per drawn point.
5. Pause button is disabled when not running and is a no-op that way.
6. Points are stored in a `points` array; resize re-renders background + all points (mode 1 recolors stored points via stored `vi`).
7. Speed and Jump are read live each frame.
8. Color labels kept (Hue: Count / Hue: Vertex / Cyan); stored points are re-colored on mode change and repainted.
9. Stats read the steps slider live; reset re-reads it.
10. Points now stored with color + vertex index (enables re-render).
11. Canvas size has a 250px lower bound.
12. Fixed a TDZ bug: `resize()` assigned `W` before its `let` declaration, silently breaking init.

Verified via headless browser: Start runs (points drawn, stats advance), auto-stops at total, Reset/Color/Pause toggle states correctly, polygon outline + fractal pattern visible.
