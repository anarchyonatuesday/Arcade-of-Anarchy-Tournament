# Arcade of Anarchy Tournament — Unified EvyMetal Fighting Game Project

This is the single master repository for the Arcade of Anarchy Tournament and its EvyMetal fighting-game systems.

## Unified project layout
- `prototype/` — early 3D demo.
- `historical/` — earlier HTML5 source builds.
- `assets/metadata/` — character hitbox and animation metadata.
- `fighting-game/` — imported EvyMetal sprite baseline, sprite manifest, and animation/runtime blueprint from the former `EvyMetal-Anarchy-Fighting-Game` repository.
- `fighting-game/docs/` — canonical sprite and animation integration requirements.
- `fighting-game/assets/` — sprite asset registry and metadata.

## Project status
- Android landscape/touchscreen remains the target platform.
- Earlier builds and original source files are retained; see `historical/`, `BACKUP_STATUS.md`, and `UNSYNCED_ASSETS.md`.
- Binary assets listed as unsynced are not claimed to be uploaded. See `UNSYNCED_ASSETS.md` for the current verified inventory.

## Development and preservation rules
- Treat this repository as the single active project going forward.
- Preserve historical builds and original artwork; put derivatives in separate folders.
- Commit every meaningful milestone and maintain `CHANGELOG.md`.
- Document asset origins, creators, licenses, and attribution requirements when known.
- Never overwrite originals without retaining a backup.
- Do not commit passwords, API keys, access tokens, or other secrets.
- Only mark a file synced after fetching it back from GitHub and verifying its content or checksum.

## Consolidation note
The current contents of `EvyMetal-Anarchy-Fighting-Game` have been imported under `fighting-game/`. Its original repository is intentionally left unchanged as a safety copy: https://github.com/anarchyonatuesday/EvyMetal-Anarchy-Fighting-Game
