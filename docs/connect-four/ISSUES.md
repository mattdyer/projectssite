# Connect Four — Issues

Found by code review of `docs/connect-four/index.html`. All 14 issues fixed in the same file.

## Critical bugs

1. **`leftPad` is never initialized** — declared as `let cellSize, boardPx, topPad, leftPad;` but `calcSize()` never assigns it. `getCellPos()` computes `x: leftPad + c * cellSize + cellSize / 2` → `NaN`, so every piece/hole is drawn at NaN coordinates and the canvas renders blank.

2. **`checkWin()` and `scorePosition()` read the global `grid`, not the board passed to `minimax()`** — the AI evaluates a hypothetical board by checking the real one. Terminal detection and evaluation are completely broken; the AI plays essentially randomly.

3. **`minimax()` undo loop removes the wrong piece** — after placing a piece it scans `r = 0 → ROWS` and clears the *topmost* piece of that color in the column, not the piece just placed (the bottom-most filled cell). This corrupts the board for every subsequent branch.

4. **`minimax()` terminal check is broken** — it tries placing YELLOW/RED in each column and calls `checkWin()` (which reads the global grid), so it never detects a win on the hypothetical board. It also never detects a win that already exists on the current board.

5. **AI win is never detected** — `aiMove()`'s `setTimeout` calls `doDrop(result.col, YELLOW)` but never checks `checkWin(YELLOW)` or `isDraw()`. When the AI wins, the game continues forever.

6. **`undoMove()` AI-mode turn logic is backwards** — after undoing 2 moves, if `moveHistory.length` is even it sets `currentTurn = YELLOW`, but an even history means the last remaining move was YELLOW's (AI), so it should be RED's turn.

7. **Animating piece is drawn twice** — `draw()` draws all static pieces from `grid` (including the just-placed piece) *and* draws the animating piece at its interpolated position. The static piece should be skipped while it is animating.

## Moderate bugs

8. **`buildColHover()` adds duplicate event listeners on every call** — it is called from `newRow()` and on every `resize`, and each call adds `pointerenter`/`pointerleave`/`pointermove` listeners to `colHover` without removing the old ones. Listeners accumulate and hover behavior degrades.

9. **`calcSize()` can produce a negative/zero `cellSize`** — `maxH = Math.min(window.innerHeight - 260, 420)` can be negative on short screens, making `cellSize` negative and the canvas invalid.

10. **`getBottomEmpty(row, col)` ignores its `row` parameter** — the function always iterates from `ROWS - 1` down; the `row` argument is dead. Misleading signature.

## Minor / dead code

11. **`newRowGame()` is dead code** — defined but never called.

12. **`scoreCenter(col, player)` ignores its `player` parameter** — unused argument.

13. **`undoMove()` does not clear `winCells`** — if a game ended with a win and the user undoes (currently blocked by the `gameOver` early-return, but the guard is the only thing preventing stale win highlights), the win pulse would persist.

14. **`minimax()` terminal check does not detect an already-won board** — if the current board already has a win for YELLOW (e.g., after a RED move that doesn't end the game), the AI should return a winning score immediately.
