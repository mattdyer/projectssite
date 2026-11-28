# Flow Fields — Issues

Found reviewing `docs/flow-fields/index.html`. All items below were fixed.

## Critical

1. **Syntax error — Unicode minus signs in `grad3` (line 212).**
   The first array literal used U+2212 (`−`) instead of ASCII `-`, so the whole
   `<script>` failed to parse and the page rendered nothing.
   Also the ternary `.length ? ... : []` was pointless — the first array was
   never used.
   **Fixed:** replaced with a single ASCII `grad3` array.

2. **Simplex noise broken with float seed (lines 219–224, 303).**
   `new SimplexNoise(Math.random() * 65536)` passed a float seed. The LCG
   `s = (s * 16807 + 0) % 2147483647` kept `s` as a float, so `j = s % (i + 1)`
   was a float, `perm[j]` was `undefined`, and the swap wrote `undefined` into
   the `Uint8Array` (stored as 0). Result: `perm` was all zeros and the noise
   function was degenerate.
   **Fixed:** `Math.floor(seed)` and integer LCG (`s = (s * 16807) % 2147483647`).

## Bugs

3. **Division by zero in turbulence force (line 426).**
   `p.x += dx / dist * force` — when a particle sits exactly on the mouse
   (`dist === 0`), `dx / dist` is `NaN`/`Infinity` and the particle is lost.
   **Fixed:** guard `dist > 0`.

4. **Canvas not refilled on resize (line 295–300).**
   `resize()` set `canvas.width/height`, which clears the canvas, but the
   background was never repainted, leaving a blank region.
   **Fixed:** repaint `#0a0a0f` in `resize()`.

## Minor / cleanup

5. **`+ 0` in LCG (line 221)** — pointless; removed.

## Not issues (checked, no change needed)

- `hueOffset` is already reset to 0 in the Reset handler.
- `bindSlider` display for `particleCount` shows the raw value — acceptable.
- `wheel` handler clamps to `[0.001, 0.03]`, matching the slider min/max.
- `mouseleave`/`touchend` clear `mouseDown`; `mouseX/mouseY` staleness is harmless.
