# Waveform Synth — Issues

Found reviewing `docs/waveform-synth/index.html`. All items below were fixed.

## Critical

1. **Presets produce broken drawing — `drawPoints` from presets have no `y`.**
   `loadPreset()` pushes `{x, val}` with no `y`, but `drawWaveform()` and
   `smoothPath()` read `p.y`. `ctx.lineTo(p.x, undefined)` → NaN → the
   waveform never renders for any preset.
   **Fixed:** presets now store `{x, y}` in pixel coordinates (derived from
   `val`), and `drawWaveform`/`smoothPath`/`sampleWaveform` all use `y`.

2. **`normalizeY` returns [0, 1], not [-1, 1].**
   `1 - (y / rect.height)` gives 0 at the bottom and 1 at the top, but the
   UI labels the canvas −1.0 to +1.0 and the presets use [-1, 1].
   **Fixed:** `normalizeY` now returns `1 - 2 * (y / rect.height)`.

3. **`sampleWaveform` feeds pixel coordinates into the audio buffer.**
   `samples[i] = smooth[idx].y` — `y` is a pixel coordinate (0..h), not a
   normalized [-1, 1] sample. The audio is distorted/clipped.
   **Fixed:** samples are normalized to [-1, 1] via `1 - 2 * (y / h)`.

4. **`freq` slider is never used.**
   `updateFreq()` sets `freq` but nothing reads it — the buffer is always
   4096 samples, so the loop rate is fixed at `sampleRate / 4096` (~10.8 Hz),
   not the selected frequency.
   **Fixed:** the buffer length is now `Math.round(sampleRate / freq)`, so
   the waveform loops at the selected frequency.

5. **`stopWaveform` closes the AudioContext.**
   `audioCtx.close()` is permanent and races with `initAudio()` (which
   checks `audioCtx.state === 'suspended'` but not `'closed'`). A subsequent
   `playWaveform()` can call `createBuffer` on a closed context and throw.
   **Fixed:** keep the AudioContext alive; stop the source node instead.

6. **Catmull-Rom formula is wrong.**
   At `t = 0` the code returns `0.5 * p1` instead of `p1` (and at `t = 1`
   it does not converge to `p2`). The interpolation is broken.
   **Fixed:** replaced with the standard Catmull-Rom formula.

7. **Triangle preset is broken.**
   `val: (i / 32) % 2 < 1 ? (i / 32) % 1 : 2 - (i / 32) % 1` produces values
   up to 2 (not a triangle wave), then `val * 0.7` scales it to up to 1.4 —
   out of range.
   **Fixed:** proper triangle wave `val = 1 - Math.abs((i / 32) % 2 - 1) * 2`,
   no extra scaling.

## Minor

8. **`smoothPath` interpolates `p.y` (pixel) but presets used `val`.**
   Fixed as part of #1 — all points now carry `y` in pixel coordinates.

9. **`drawWaveform` draws points at `p.x, p.y` but presets had no `y`.**
   Fixed as part of #1.

## Not issues (checked, no change needed)

- `resize()` sets `canvas.width` (resetting the transform) then applies
  `ctx.scale(dpr, dpr)` — correct.
- `getPos` handles both mouse and touch — correct.
- `mouseleave`/`touchend` clear `isDrawing` — correct.
- `visualize()` clears and redraws the canvas each frame — correct.
- `updateShape` redraws on change — correct.
