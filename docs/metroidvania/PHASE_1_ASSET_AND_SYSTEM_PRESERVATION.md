# Phase 1 — Metroidvania Asset & Systems Preservation Audit

Date: 2027-01-01
Project: Arcade of Anarchy Tournament — Metroidvania Beat-'em-up conversion
Status: Phase 1 started; audit/documentation baseline only

## Objective

Preserve the existing fighting-game implementation and identify the exact assets and systems that can be reused in a side-scrolling, exploration-driven beat-'em-up. Do not overwrite or silently reinterpret original assets. All gameplay adaptations must be additive and separately versioned.

## Confirmed repository inventory

The active repository currently contains:
- `assets/metadata/EvyMetal_Hitbox_Profile.json`: EvyMetal hurtbox and six authored move hitbox definitions.
- `assets/metadata/UltraCombo_Cybernetic_Animation_Atlas.json`: 9-column × 15-row atlas metadata, 160 × 160 frames, 135 frame entries, animation row labels, and per-frame hurtbox/attackbox records.
- `fighting-game/assets/evymetal_sprite_manifest.json`: registry describing four original EvyMetal GIF animation references and their dimensions/timing.
- `fighting-game/docs/EVYMETAL_SPRITE_BLUEPRINT.md`: source-of-truth and runtime integration requirements.
- Historical HTML builds and the 3D prototype under `historical/` and `prototype/`.

## Important availability limitation

The repository inventory does **not** currently contain the binary sprite GIFs/PNGs or the large integrated HTML builds listed in `UNSYNCED_ASSETS.md`. The manifest describes source assets, and the blueprint says runtime atlases are embedded in an integrated HTML build, but that build is not present in this repository tree. The existing EvyMetal hitbox profile and Ultra///Combo! atlas metadata are present; a corresponding 7th Soul sprite/animation atlas or hitbox file was not found in the current tree.

Therefore:
- This phase does not claim that all three characters' sprite pixels, animation frames, or effects are currently available in GitHub.
- Do not generate replacement sprites or fabricate missing frame mappings as if they were original assets.
- Before implementation can reuse exact pixels, retrieve the missing source build/assets from the preserved Library archive or another user-provided source and verify them.
- Keep the existing files byte-for-byte unchanged.

## Existing system → new use

| Existing system / asset | Metroidvania use | Phase 1 handling |
|---|---|---|
| EvyMetal sprites | Main playable character | Preserve originals; map existing states after source atlas recovery |
| Idle/movement frames | Idle, walk, run and exploration transitions | Reuse only verified frames; add traversal states separately if absent |
| Attack/combo/special frames | Real-time beat-'em-up combat | Preserve frame order and timings; adapt move selection, not source art |
| EvyMetal hitboxes | Attack collision and damage detection | Preserve source profile; add a separate side-scroller collision layer |
| Character atlases | Shared sprite rendering | Retain source atlas coordinates and stable foot anchors |
| Reusable animation system | Common character animation runtime | Separate animation data from character-specific configuration |
| 7th Soul sprites | Future playable character or companion | Await verified sprite/animation source and metadata |
| Ultra///Combo! sprites | Future playable character or companion | Preserve 135-frame atlas metadata; recover corresponding atlas pixels |
| Magic / Grimoire VFX | Combat specials and ability-gated exploration interactions | Preserve VFX source; define ability triggers separately |
| Existing controls | Exploration and combat | Keep current bindings documented; add movement/traversal mapping as a separate profile |

## Collision adaptation rules

The EvyMetal hitbox profile uses fighter-local coordinates with +x facing the opponent and y=0 at the ground line. Preserve that coordinate convention in the original profile.

For the side-scroller, introduce a separate world-collision layer:
1. Character hurtboxes follow the character's world position and facing.
2. Attack hitboxes are active only on their authored animation frames.
3. Flip local x coordinates when facing left; do not mutate source definitions.
4. Add a separate ground/depth lane or 2.5D alignment test for enemy targeting. Existing fighter hitboxes alone do not define depth-lane eligibility.
5. Keep platform/world collision separate from attack hitboxes.
6. Add explicit projectile handling for ranged Grimoire effects.
7. Validate hitboxes with an in-engine debug overlay before balance changes.

## Reusable animation system requirements

- One character-independent animation player, with character-specific atlas/sequence configuration.
- Explicit states, frame sequences, frame durations, loop flags, and transition rules.
- Elapsed simulation time drives animation; render frequency must not change animation speed.
- Stable bottom-center/foot baseline across frames.
- World coordinates remain separate from screen coordinates; camera transform is applied once.
- Source frames remain untouched; processed atlases and extracted frames live in separate folders with provenance.
- Combat hitbox activation is synchronized to simulation frame/state, not visual guesses.

## Control adaptation target

Keep the existing landscape/mobile intent. Proposed control roles (exact button placement and bindings to be finalized in the controls phase):
- Left virtual stick: move left/right; up/down for ladder or depth-lane movement where supported.
- Jump: jump / confirm traversal.
- Primary attack: light combo chain.
- Secondary attack: heavy attack / launcher.
- Special: equipped Grimoire or character ability.
- Interact: doors, switches, NPCs and pickups.
- Dodge/dash: unlocked traversal/combat ability.

Do not remove existing combat actions; map them into the new profile and retain the original fighting-game control profile for reference.

## Phase 1 completion checklist

- [x] Record current repository tree and existing metadata files.
- [x] Inspect EvyMetal hitbox profile and Ultra///Combo! animation metadata.
- [x] Inspect sprite manifest and preservation blueprint.
- [x] Record missing binary assets and 7th Soul metadata as blockers, not assumptions.
- [x] Establish separate-source / additive-adaptation rules.
- [ ] Recover and verify original integrated sprite build and binary assets.
- [ ] Inventory exact EvyMetal, 7th Soul and Ultra///Combo! frame sequences and VFX.
- [ ] Verify hitbox coordinate assumptions against actual source frames.
- [ ] Define character configuration schemas for the reusable animation runtime.

## Next phase gate

Do not begin replacing the fighting-game runtime or claim a playable Metroidvania conversion until the source build and required sprite pixels are available and verified. The next implementation milestone is to recover the original assets, then build a side-scroller test scene that uses EvyMetal's existing idle, movement and attack frames with the preserved hitbox profile.
