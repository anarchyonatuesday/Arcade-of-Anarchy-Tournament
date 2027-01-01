# EvyMetal Metroidvania prototype — Phase 1.2

## Current implementation
A standalone side-scrolling combat harness has been created under the local Phase 1.2 package. It contains:
- A reusable animation player using the recovered Build 23 animation FPS and frame counts.
- EvyMetal idle, walk, dash/run, jump, light, heavy and special states.
- Frame-indexed original hurtboxes and attackboxes.
- Light-to-heavy buffered chaining.
- A side-scrolling test arena with a training drone and visible collision overlays.

## Source verification
- Atlas: 1760 × 2080, 11 columns × 13 rows, 160 × 160 frames.
- Animation states: 13.
- Original hitbox records: 143.
- Authored attackbox frames: 24.

## Validation
JavaScript syntax and Node controller checks passed for idle initialization, walking, running, jumping, light attack startup, activation of an original attackbox, and light-to-heavy chaining.

Headless Chromium did not complete startup in the available execution environment. Visual browser playtesting is therefore still pending; it is not marked as passed.

## Integration boundary
The repository's existing `prototype/` currently contains the earlier 3D demo. The new side-scroller is kept as a separate prototype module so the 3D demo is not overwritten or silently repurposed. The runnable local package includes the original atlas. The binary atlas is not yet synced as a GitHub blob; the local ZIP is the complete handoff.

## Run locally
Extract the Phase 1.2 ZIP, then serve its `phase1_2` directory with any local static HTTP server and open `EvyMetal_Metroidvania_Combat_Test.html`. ES modules and JSON imports require HTTP(S), not a direct file:// launch.
