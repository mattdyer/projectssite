# Battleship — Issues

Findings from reviewing docs/battleship/index.html (single-file app, 10x10 board, 5 ships).
All issues below have been fixed in the code and verified by simulation in a headless browser.

## Critical

1. **Win/loss branches swapped** (checkWinCondition).
   `playerShipsSunk` counted enemy ships sunk by the player, while `computerShipsSunk` counted the
   player's ships sunk by the AI. The branch `playerShipsSunk >= 5` showed the defeat screen and
   `computerShipsSunk >= 5` showed the victory screen — backwards.
   **Fix:** split into `enemyShipsSunk` (player sinks enemy ships) and `playerShipsSunk` (AI sinks
   player ships). Victory = enemyShipsSunk >= 5; Defeat = playerShipsSunk >= 5.

2. **Manually placed player ships never recorded `_cells`** (placeShip).
   Only random placement (randomizePlayerShips) and enemy placement stored `ship._cells`. Manually
   placed ships could never be hit by the AI, never be marked sunk/rendered, and could never sink —
   making the defeat condition unreachable for a manually placed fleet.
   **Fix:** placeShip now computes `cells` and stores `ship._cells` on placement.

3. **Turn soft-lock after an enemy hit** (computerTurn, hit branch).
   fireAt sets `playerTurn = false` on a player miss and schedules computerTurn via setTimeout. On
   an enemy hit (the hit branch of computerTurn), `playerTurn` was never restored — the player could
   never fire again.
   **Fix:** `playerTurn = true` is now set in both branches of computerTurn.

## Bugs / logic errors

4. **Redundant double `canPlace` check in placeShip** (`if (!drag) return` followed by a second
   `if (canPlace(...))`). Removed; a single guard now applies. The `drag` parameter is vestigial but
   kept for call-site compatibility.

5. **Dead `computerMisses` array** — declared and initialized, never populated or read (isComputerMiss
   reads the DOM). Removed.

6. **Dead no-op code in computerTurn** — `setTimeout(() => {}, 400)` in the miss branch and
   `isComputerHit(r, c, true)` with an ignored third argument. Both removed. Also removed the
   no-op `computerHits.filter(...)` "remaining" block at the top of computerTurn.

7. **Misleading counters/messages** — fireAt/computerTurn used `playerShipsSunk` for enemy-ships-sunk
   and `computerShipsSunk` for player-ships-sunk (opposite semantics), and the "(5 - N remaining)"
   messages were computed off the wrong counter. **Fix:** rename counters (enemyShipsSunk /
   playerShipsSunk) and recompute remaining against the correct counter.

8. **Target-mode never engaged** — `computerTargetMode` was initialized and reset but never set to
   true, so the AI could never switch to target mode after hits. **Fix:** set
   `computerTargetMode = true` whenever `computerHits` is non-empty.

9. **Preview guard** — previewPlacement called `getNextShipSize()` which returns 0 when all ships are
   placed (harmless but sloppy) and `placeShip` also crashed on null `_cells`.
   **Fix:** getNextShipSize removed; previewPlacement uses getNextShipIdx and returns early when no
   ship is left to place.

10. **Button label semantics** — the rotate button showed the current direction as ↕/↔, ambiguous with
    the actual placement direction. **Fix:** label now reads "Direction: Horizontal" / "Direction:
    Vertical".

11. **renderPlayerBoard crash risk** — sunk-cell rendering iterated `ship._cells` unguarded; a ship
    placed before a reload could leave `_cells` null and crash the render. **Fix:** guard
    `ship._cells` (and iterate directly).

## Robustness

12. **No safety counter in ship-placement loops** — placeComputerShips and randomizePlayerShips
    used unbounded `while (!placed)` loops. Unlikely to hang at 10x10 with these ship sizes, but a
    hard cap (500 attempts) is cheap insurance. **Fix:** added attempt counters.

13. **Stale counter reset in randomize/clear** — both placed `playerShipsSunk = 0` in the placement
    phase; also now reset `enemyShipsSunk`. Cosmetic but correct.

14. **`init()` did not reset placement-phase counters consistently** — now resets both
    `enemyShipsSunk` and `playerShipsSunk`, and places no initial boards (the startGame flow handles
    it).

## Verified by simulation

6 full games simulated in a real browser (init → randomize → startGame → fire/computerTurn loop):
- All ships get `_cells` on placement.
- Both outcomes fire: "💥 Defeat!" (player ships sunk 5/5) and "🏆 Victory!" (enemy ships sunk 5/5).
- No soft-locks; overlays appear; remaining-time messages use correct counters.
