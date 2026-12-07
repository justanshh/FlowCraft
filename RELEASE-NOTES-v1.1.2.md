# FlowCraft v1.1.2

## Fixes

- **Preview no longer stops mid-curve.** When the panel opened or a preset was picked, the one-shot preview could stop at the starting position (around 0.45) instead of the end of the curve. It now runs to 1.0, holds there briefly, then stops.
- **Play/pause no longer loops forever.** Resuming used to restart a continuous ~30 fps repaint loop, which made the panel feel laggy. Play now resumes from the current playhead, runs one pass to the end, then stops.

## Performance

- **Default section is lighter.** The 25-preset default grid no longer draws handle dots and tangent lines for every thumbnail; only the selected preset gets them. The curves and endpoint dots are unchanged.
- **Thumbnail geometry is cached.** The preset grid reuses its measurements between frames instead of rebuilding 25 objects every preview tick.
- **Sampled curves are cached.** The main curve, the grey reference curve and the preview-bar ticks are computed once per curve/layout and reused on every preview frame instead of repeating ~60 bezier evaluations.
- **Preview is smoother.** The frame interval is now 20 ms (~50 fps) instead of 33 ms (~30 fps), and the one-shot preview stops after one pass instead of looping.

## UI & workflow

- **Section menu.** Clicking the preset section title now opens a menu listing every section with its preset count, so "user saved" is one click away instead of nine. Shift-click still jumps to the previous section.
- **Saved-preset management.** The star in the curve row is a real toggle now: filled when the current curve is already saved, hollow when it is not. Click to save or remove it. Right-click a saved preset in the grid to delete it. Double-click (or Alt-click) a saved preset to rename it.
- **No more overlapping controls in narrow docks.** The graph, preview bar, readout, action row and section header each get their own vertical space, thumbnails always fit inside their row, and labels are skipped when the row is too short to hold them.

## Notes

- No changes to presets, curve math, or how curves are applied to keyframes.
- Runs on EffectCraft v0.19 and older versions as before.

**Download:** `FlowCraft.jsx` (install via EffectCraft → Scripts → Install UI Panel)
