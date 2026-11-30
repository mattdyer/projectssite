# Solar System Simulator — Issues

Issues found by static review of docs/solar-system-simulator/index.html (single-file app).

## 0. Script never runs — duplicate `const grd` (CRITICAL)
`drawPlanet()` declares `const grd` twice in the same function scope (glow gradient and planet body gradient), which is a SyntaxError in strict semantics; the whole script fails to parse and the app is completely dead (canvas stays blank, no controls work).
Fix: rename the second gradient to `bodyGrad`.

## 1. Wheel zoom math is wrong
`wheel` handler computes:
    camX = (e.clientX - W / 2) / camZoom - worldX;
    camY = (e.clientY - H / 2) / camZoom - worldY;
The sign is inverted and the formula is wrong — world-space point under the cursor is not preserved.
Correct: camX = worldX - (e.clientX - W / 2) / camZoom; camY = worldY - (e.clientY - H / 2) / camZoom.

## 2. Speed slider range inconsistent with clamp logic
Slider is `min=0 max=5 step=0.1 value=1`, but `changeSpeed()` clamps speed to [0.1, 10].
⏩ can raise speed above the slider max (browser silently clamps .value), and speed=0 (allowed by the slider) freezes time while the Pause button stays un-pressed and the label reads 0.0× — inconsistent.
Fix: make slider min=0.1 max=10 to match the clamp.

## 3. Sun info panel shows "Distance from Sun: undefined AU"
`getPlanetAt()` returns an ad-hoc Sun object without `dist`; `showPanel()` unconditionally prints `p.dist + ' AU'`.
Fix: display "—" (or omit) for the Sun.

## 4. Hit-testing uses falsy `_sx` check
`if (!p._sx) continue;` treats 0 as "never rendered" — a planet exactly at screen x=0 would be unclickable.
Fix: check `p._sx === undefined`.

## 5. Pinch-zoom leaves camera without the one-finger drag anchor
After a 2-finger pinch ends with one finger still down, `dragging` stays false; the remaining finger does not pan until a new touchstart. Minor UX issue.
Fix: on touchend with exactly one remaining touch, re-anchor dragStart to that finger and set dragging=true.

## 6. No keyboard/accessibility and reduced-motion affordance (minor)
Buttons exist; slider has no aria-label. Minor polish, noted.

## Status
All issues above have been fixed in index.html and verified in a headless browser (no console errors; Sun/Earth clicks open the panel; close works; speed/pause buttons work; zoom-to-cursor preserves the world point under the cursor).
