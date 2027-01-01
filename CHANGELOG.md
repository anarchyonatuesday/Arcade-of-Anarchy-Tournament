# Changelog

## 2027-01-01 — Unified repository consolidation
- Consolidated the EvyMetal fighting-game sprite baseline, manifest, and animation blueprint under `fighting-game/`.
- Updated the root README to identify this repository as the single active project.
- Kept the former source repository unchanged as a safety copy; no repositories were deleted.

## 2027-01-01 — Backup verification pass
- Verified GitHub write access and read back all committed text files.
- Uploaded and verified the 3D demo, HTML5 v1, HTML5 v2 mobile/fullscreen, EvyMetal hitbox profile, and Ultra///Combo! animation metadata.
- Materialized the Library backup ZIP and confirmed ZIP integrity (13 entries); checked its included SHA-256 manifest.
- Recorded the remaining binary-upload limitation and unsynced assets in BACKUP_STATUS.md.

## 2027-01-01 — Repository initialization
- Initialized the GitHub repository.
- Added README.md and documented backup and preservation rules.
- Recorded Build 19 as the latest known game build in the ChatGPT Library.

## 2027-01-01 — Expanded mirror inventory
- Updated README with repository layout and current sync status.
- Added UNSYNCED_ASSETS.md enumerating remaining HTML builds, sprite atlases, artwork, and chart images.
- Rechecked ZIP integrity and recorded its SHA-256 checksum.
- Confirmed binary upload remains blocked by the available GitHub connector; no unverified files are labelled as synced.

## 2027-01-01 — Phase 1 Metroidvania conversion started
- Added an asset and systems preservation audit for the side-scrolling Metroidvania beat-'em-up direction.
- Documented confirmed EvyMetal hitbox and Ultra///Combo! animation metadata, reusable animation requirements, collision adaptation rules, and proposed control roles.
- Explicitly recorded missing binary sprite assets, integrated builds, and 7th Soul metadata as recovery blockers; no original assets were overwritten or claimed as synced.

## 2027-01-01 — Phase 1.1 asset recovery
- Recovered the Build 23 integrated HTML source and three embedded transparent character atlases from the Library.
- Verified atlas dimensions and 160×160 frame-cell grids for EvyMetal, 7th Soul and Ultra///Combo!.
- Created a local side-scroller animation test and provisional sprite manifest; exact state-row mappings and timing remain subject to runtime-code verification.
- Recorded that recovered binary assets are preserved locally but are not yet synced as GitHub blobs.

## 2027-01-01 — Phase 1.2 EvyMetal animation and combat integration
- Extracted Build 23's exact 13-state animation map (row, frame count, FPS, loop flags), original move timing data, and all 143 frame hitbox records (24 authored attackbox frames).
- Built a reusable animation player and EvyMetal side-scrolling controller with idle, walk, run/dash, jump, light, heavy, and Grimoire animation states.
- Added light-to-heavy cancel-window chaining and frame-indexed hitbox visualization in the browser test.
- Packaged the recovered atlas, verified manifest, source module, browser test, and implementation notes locally. Binary atlas is not yet committed to GitHub; browser playtesting and main-game integration remain outstanding.


## 2027-01-01 — Phase 1.2 runtime correction and validation
- Corrected attack timing to follow the source animation frame clock instead of mixing 60 Hz combat ticks with 10–12 FPS animation playback.
- Added original-frame attackbox collision, mirrored hurtbox positioning, and light-to-heavy buffering to the local EvyMetal controller test.
- Passed Node syntax and behavior checks for idle, walk, run, jump, light attackbox activation, and light-to-heavy chaining.
- Recorded the browser startup limitation and integration boundary in `prototype/metroidvania/PHASE_1_2_VALIDATION.md`; browser visual playtesting remains pending.
- Preserved the existing 3D demo; binary atlas remains in the local validated package and is not yet synced to GitHub.
