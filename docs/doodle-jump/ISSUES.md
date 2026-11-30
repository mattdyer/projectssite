# Doodle Jump — Issues Found & Fixed

Audit of `docs/doodle-jump/index.html` (single-file HTML5 canvas game).

## Issues found

### 1. Infinite loop when platforms array is empty
**Location:** `update()` — platform generation
**Problem:** `Math.min(...platforms.map(p => p.y))` on an empty array returns `Infinity`. The `while (highestPlat > camera - H)` loop then never terminates (`Infinity > camera - H` is always true, and `genPlatform(Infinity - ...)` keeps returning `Infinity`).
**Fix:** Guard with `platforms.length ? Math.min(...) : camera - H`. When the array is empty the loop simply doesn't run (the player has fallen below all platforms, so `endGame()` is imminent anyway).

### 2. Window resize mid-game leaves stale geometry
**Location:** `resize()` / `window.addEventListener('resize', ...)`
**Problem:** `resize()` only updated `W`/`H` and canvas dimensions. Player position, platforms, and camera were left in absolute coordinates relative to the old dimensions — the player could end up off-screen or the platforms could be misplaced.
**Fix:** The resize listener now re-initializes the game (`init()` + `loop()`) when a game is in progress, so all state matches the new dimensions.

### 3. Negative platform x on narrow screens
**Location:** `genPlatform()`
**Problem:** `x: Math.random() * (W - def.w)` produces a negative x when `W < def.w` (narrow screens), placing platforms off-screen.
**Fix:** Clamp with `Math.max(0, W - def.w)`.

### 4. `endGame()` left a stale animation frame id
**Location:** `endGame()`
**Problem:** `endGame()` set `gameOver = true` but never cancelled `animId`. The loop stops scheduling new frames, but the stale id lingered and `startGame()` had to cancel a stale id.
**Fix:** `endGame()` now cancels `animId` and nulls it.

### 5. Canvas frozen after game over
**Location:** `endGame()`
**Problem:** After game over the canvas froze on the last frame — no animation ran behind the game-over overlay.
**Fix:** `endGame()` now restarts the idle animation (`idleDraw`) so the canvas keeps animating behind the overlay.

### 6. `endGame()` timeout could fire after a restart
**Location:** `endGame()` — `setTimeout(..., 500)`
**Problem:** The 500ms timeout unconditionally showed the game-over screen. If the game was restarted before the timeout fired, the game-over screen would appear over the fresh game.
**Fix:** The timeout now checks `if (!gameOver) return;` before showing the overlay.

### 7. `startGame()` left a stale `animId`
**Location:** `startGame()`
**Problem:** `startGame()` cancelled `animId` but didn't null it, so a stale id could linger.
**Fix:** `startGame()` now nulls `animId` after cancelling.

## Verification
- `node --check` on the extracted `<script>` block: **SYNTAX OK**
- All fixes applied to `docs/doodle-jump/index.html`
