# DreamwildWorld

A production tracker and creative source of truth for DreamwildWorld videos.

This repository stores story concepts, release plans, episode scripts, shot lists, image/video assets, generation prompts, audio direction, edit notes, exports, and publication records.

## Production principles

- One folder per story/series; one folder per episode.
- Keep reusable character and world references separate from episode-specific assets.
- Save the exact prompt used for every generated image or video clip.
- Track asset status and provenance. Never mark an asset complete until the generated file has been reviewed.
- Keep approved story canon in the story bible. Put experiments and alternate versions in a clearly named drafts folder.
- Store lightweight assets in Git. For large video files, use Git LFS or external storage and commit a manifest with the file name, checksum, dimensions, duration, and storage location.
- Never commit API keys, credentials, or private account data.

## Current stories

| Story | Working title | Status |
|---|---|---|
| `stories/new-wolf-world/` | New Wolf World: The Exiled Alpha | Pilot package documented; rendered/release status unverified |

## Status vocabulary

- `idea` — concept only
- `development` — story and production planning
- `assets-in-progress` — references or generated assets being prepared
- `ready-to-generate` — prompts and inputs checked
- `generating` — video generation underway
- `editing` — assembly, sound, narration, captions
- `review` — awaiting creative/technical review
- `approved` — final export approved
- `scheduled` — publication scheduled
- `released` — published
- `on-hold` / `cancelled` — paused or stopped

## Repository map

- `stories/` — series bibles, season/arc plans, episode records and scripts
- `assets/` — approved reusable character/world references
- `prompts/` — reusable prompt templates and global style rules
- `production/` — workflows, checklists and export standards
- `releases/` — release calendar and publication records
