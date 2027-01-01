# EvyMetal Sprite & Animation Blueprint

Project: Arcade of Anarchy Tournament
Baseline: 2027-01-01 — Sprite Baseline 1
Canonical character: EvyMetal

## Source-of-truth rules
1. The four GIFs in assets/originals/evymetal/ are preserved original animation assets. Never overwrite, recompress, recolor, crop, or resample them.
2. The current integrated HTML build is the runnable reference. Its runtime sprite atlases are embedded as data URIs.
3. Use assets/evymetal_sprite_manifest.json as the asset registry. Derived atlases, trimmed frames, and optimized formats belong in separate processed/ or generated/ folders and must retain provenance.
4. Preserve earlier versioned builds. Add new versioned builds and append to CHANGELOG.md.
5. Record source, creator/provenance when known, dimensions, timing, and SHA-256 for new assets. Never invent licensing or authorship data.

## Runtime integration requirements
- Use one canonical EvyMetal asset registry and explicit animation-state-to-atlas/frame mapping.
- Keep world coordinates separate from canvas/screen coordinates; apply camera transforms once at render time.
- Clamp fighter world positions to stage bounds and rendered sprite footprint to the visible playfield.
- Use a fixed simulation timestep with requestAnimationFrame for presentation; cap accumulated delta after tab suspension and avoid competing animation loops.
- Advance animation from elapsed simulation time, not render-call count. Define per-state frame sequences, durations, loop flags, and transitions.
- Keep a stable foot/baseline anchor across frames. Cache trim metadata; never calculate a different anchor per frame.
- Keep image-smoothing policy explicit and consistent with the rendering target.
- Do not use CSS flashing, random sprite offsets, or repeated image reinitialization as animation. Time-bound hit flashes and layer VFX separately.
- Keep collision/hurt/attack boxes in character-local coordinates and transform with the same world position and facing as the sprite.
- Test landscape mobile viewport, resize/orientation changes, fullscreen, pause/resume, tab suspension, and all animation transitions.

## Acceptance checks
- EvyMetal remains visible and inside the stage in idle, movement, air, hit, attack, combo, special, victory, and defeat states.
- No teleporting, screen-wide flashing, frame-origin jumps, clipping, or frame-dependent speed changes.
- Timing stays stable across display refresh rates.
- Sprite dimensions and foot placement remain consistent between states.
- Existing controls and title/menu transitions remain functional.
