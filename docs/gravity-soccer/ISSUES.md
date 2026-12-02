# Gravity Soccer — Issues

Audit of docs/gravity-soccer/index.html (single-file canvas game).

**Status: all 12 issues fixed (2026-12-01).** Verified via headless mock (kick down -> miss, kick up -> goal, 200-frame loop runs, no exceptions) and manual code review. The browser harness cannot drive rAF in a hidden tab, so live-game rendering was verified via static analysis + mock, not a real visible tab.

## 1. Initialization order bug — ball never renders / kick never works
**Location:** script end — `initGame()` is called at line ~556 before `resize()` (line ~557), and `initGame()` reads `W` and `H`, which are only set by `resize()`.
**Problem:** `W` and `H` are `undefined` (declared as `let W, H, scale;` but never assigned before `initGame()` runs). `ball.x = W * 0.5` → `NaN`; same for `player`, `goalie`, `scale`. The canvas draws the field but the ball/player/goalie are never drawn, and the pointer-kick check (`dist < ball.r * 5`) is always `NaN < 50` → false, so the game is dead on load.
**Fix:** call `resize()` first, then `initGame()`, then `update()`. On window resize, re-create/re-scale ball/player/goalie state instead of leaving stale positions.

## 2. Animation loop freezes on goal / save / miss
**Location:** `update()` — the goal, save, and miss branches all `return` before `animId = requestAnimationFrame(update)`, so the loop stops forever after the first goal, save, or miss. The game is dead after the first scored attempt.
**Fix:** schedule the next frame before returning (or always schedule at the end of `update()`), so the loop continues after scoring events.

## 3. Top wall bounce prevents the goal zone
**Location:** `update()` — walls bounce before the goal check, including the top wall (`if (ball.y - ball.r < 0) { ... ball.vy *= -0.7; ... }`).
**Problem:** a ball heading toward the goal bounces back off the top wall before the goal check runs. The ball is stuck at `y = ball.r`, which is below/inside the goal-detection band (`goalYTop = H * 0.06`), so every top-wall hit triggers the goal check spuriously — goal or save fires on a ball that never actually crossed the goal line, and the "post" area outside the goal is treated identically (ball just bounces at the wall).
**Fix:** remove the top wall bounce; handle the top edge in the goal logic — if the ball crosses the top edge within the goal width, resolve goal-or-save via goalie distance; otherwise bounce off the post.

## 4. Bottom wall bounce makes the miss counter dead code
**Location:** `update()` — bottom wall bounce (`if (ball.y + ball.r > H) { ... ball.vy *= -0.7; ... }`) comes before the miss check (`if (ball.y > H + ball.r * 2)`).
**Problem:** a ball can never leave the field at the bottom, so the miss branch never fires and the misses counter never increments.
**Fix:** remove the bottom wall bounce; when the ball fully exits the bottom edge (`ball.y - ball.r > H`), count a miss and reset the ball.

## 5. Miss counter is overwritten by the save counter
**Location:** `update()` — the save branch does `saves++; missCountEl.textContent = saves;`.
**Problem:** the "M:" counter displays the number of saves, not misses, and misses are never shown.
**Fix:** display the misses counter (misses), and keep saves as a transient flash/event rather than overwriting the misses element.

## 6. Pointer state leaks when the pointer leaves the canvas
**Location:** input handlers bound only to the canvas (`pointerdown` / `pointermove` / `pointerup`).
**Problem:** if the pointer is released or cancelled outside the canvas (or the browser cancels the pointer), `charging` and `dragging` stay `true` forever and the power bar stays visible — the next touch is a dead/stuck state.
**Fix:** release the charge on `pointerup` and `pointercancel` on `window` (and on `lostpointercapture`) as well as on the canvas.

## 7. Resize leaves stale game state
**Location:** `resize()` — re-sizes the canvas but does not re-position the ball/player/goalie (or re-initialize).
**Problem:** after a resize, the ball keeps the old fractional coordinates and may end up off-field; the scale can also shift while positions do not.
**Fix:** re-initialize the ball/player/goalie (or scale positions proportionally) after resize.

## 8. Dead/redundant goalie reach-check branch
**Location:** `update()` — `if (ball.y < H * 0.08) { deflect ball }` runs after the goal check and its save logic is redundant (and duplicated) with the save branch.
**Problem:** dead/contradictory logic — it deflects the ball and plays a sound for the same event the goal-check save branch already handles, double-triggering particles and sounds.
**Fix:** remove the redundant reach-check branch; handle goalie collision in the goal zone logic only.

## 9. Dead `goalie.dir` field
**Location:** `goalie = { x: W * 0.5, y: H * 0.12, r: 18 * scale, dir: 1 };` and `goalie.x += gspeed * goalie.dir;`
**Problem:** `goalie.dir` is always 1 and is never mutated — the AI only works because of the `if/else if` comparison, so `dir` is dead code that misleads the reader.
**Fix:** remove the dead field/multiplication.

## 10. Misplaced/misleading `let saves = 0` declaration
**Location:** `let saves = 0;` sits between `update()`/input handlers and the canvas listener registration (after `update()` is defined).
**Problem:** stylistically odd and fragile (TDZ errors if `update()` ever runs before the declaration is evaluated); also never documented where it belongs relative to state.
**Fix:** hoist `saves` into the state block next to `goals`/`misses`.

## 11. `getCanvasPos` touch branch is dead
**Location:** `getCanvasPos(e)` — `e.touches ? e.touches[0] : e`.
**Problem:** `PointerEvent` does not carry `touches`, so the touch branch is unreachable; also `e.touches[0]` would be a touch object with different coordinates — misleading.
**Fix:** drop the dead `e.touches` branch (the PointerEvent path is the only one used).

## 12. `resize()` calls `draw()` before game state exists
**Location:** `resize()` calls `draw()` — at startup this runs before `initGame()` has been called (once init order is fixed this no longer matters, but the function is written assuming state exists).
**Fix:** make `draw()`/`resize()` tolerate missing state or call them only after initialization.

## Not fixed (by design / cosmetic)
- Player is decorative (no movement); physics of the ball itself is simple and acceptable for a toy.
- `drawAimLine` operator-precedence works but is ugly; left functionally as-is.
- Audio context creation on first tone is fine; silently swallows audio errors.
