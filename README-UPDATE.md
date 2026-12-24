# FlowCraft: Feature Update Notes

This document describes the changes in the `feature/graph-resize-speed-mode` branch. It is kept separate from the project's original README.

## Editor and layout improvements

- Added a draggable divider so the graph and preset library can be resized independently.
- Added an independent scrollbar for the preset library.
- Added mouse-wheel scrolling through presets.
- Prevented the preset library from shrinking the graph when presets are added.
- Improved dropdown and pointer interaction handling.

## Value and Speed Graph

- Added a toggle between Value Graph and Speed Graph editing.
- Added Speed Graph controls for outgoing and incoming speed.
- Added square controls for vertical speed adjustment.
- Kept the original Value Graph workflow available.
- Enlarged the white arch in the Speed Graph display.

## Preset management

- Added custom preset saving, renaming, overwriting, and deletion.
- Updated preset matching and curve conversion to account for the active graph mode.

## Diagnostics

- Added debug logging to help investigate runtime errors.

## Validation

- JavaScript syntax check passed.
- Runtime behavior has not been independently verified in EffectCraft. Test panel resizing, preset scrolling, dropdown interaction, both graph modes, and applying curves to selected keyframes before merging.
