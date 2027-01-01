# Phase 1.1 — Original Asset Recovery & Frame Verification

Date: 2027-01-01
Status: Recovery successful from the ChatGPT Library; runtime test package created locally.

## Recovery result

Recovered the integrated Build 23 HTML source:
- File: `Arcade_of_Anarchy_Tournament_Combat_Lab_Sprite_And_Controls_Fix.html`
- Size: 7,684,822 bytes
- SHA-256: `00548b6ba184d27bebcb2049d27c45b35c1f321a153881ce2877366ab196e1c7`

The HTML embeds three transparent RGBA character atlases. These were extracted byte-for-byte from the source HTML data URIs:

| Character | Atlas dimensions | Frame cell | Grid |
|---|---:|---:|---:|
| EvyMetal | 1760 × 2080 | 160 × 160 | 11 × 13 |
| 7th Soul | 1600 × 2240 | 160 × 160 | 10 × 14 |
| Ultra///Combo! | 1440 × 2400 | 160 × 160 | 9 × 15 |

The Ultra///Combo! dimensions independently match the existing 9×15 metadata file. The atlas pixels include transparent backgrounds and recognizable idle, locomotion, attack, combo, special and ultimate sequences for all three characters.

Also recovered the original `Neon Rogue Mage Animation Frames.gif` (466,991 bytes), a separate labelled composite reference atlas, and the integrated Build 23 source itself.

## Frame verification status

**Verified from bytes:** exact image dimensions, RGBA format, 160×160 cell size, and grid dimensions for all three embedded atlases.

**Not yet certified as final:** exact row-to-animation-state mappings and individual frame timing. The atlas rows visually correspond to idle, walk/run, jump, attacks, combos, specials and ultimate sequences, but the mapping must be checked against Build 23's runtime animation configuration before production use. The manifest and test harness label these row mappings as provisional.

## New reusable animation test

A local browser test was created:
- `Metroidvania_Animation_Test.html`
- `metroidvania_sprite_manifest.json`
- `PHASE_1_1_RECOVERY_README.md`

The test uses the recovered transparent atlases and includes character selection, a side-scrolling stage, movement, jumping, and manual state selection. EvyMetal has initial light/heavy/special/combo test inputs. This is a proof-of-use harness only: hitbox timing, combo cancel windows, enemy collision and production-grade animation transitions are not yet validated.

## Preservation and sync

The original Build 23 HTML, original GIF and recovered atlas images are preserved unchanged in the recovery package. The new test and manifest are derivatives.

The recovery package is currently a local downloadable artifact. The binary atlases and original GIF are **not yet committed as GitHub blobs**; the existing GitHub connector's binary-upload limitation still applies. Do not mark them as synced in the repository until exact bytes are committed and read back.

## Next verification gate

1. Compare the manifest's provisional state-row mapping against Build 23's JavaScript animation configuration.
2. Extract/verify frame sequences and durations, including attack-active frames.
3. Bind EvyMetal's existing hitbox profile to the verified animation frames without changing source hitbox data.
4. Add the side-scroller's separate ground/platform/depth collision system.
5. Test walking, attack recovery, light-to-heavy combo chaining and special playback in the side-scrolling harness.
