# DreamwildWorld

**DreamwildWorld is a multi-story video universe and production-tracking repository.** It is designed to manage several independent fantasy, mythology, creature, and cinematic short-form stories, each with its own canon, characters, episodes, assets, prompts, and release history.

This repository is the source of truth for planning and tracking what we make and publish. A story can have one standalone short or grow into a long-running series. Stories must remain independent unless a crossover is deliberately approved.

## Stories in development

| Story ID | Story / series | Current status | Entry point |
|---|---|---|---|
| `NWW` | New Wolf World: The Exiled Alpha | Pilot documentation established; render/release unverified | [Story folder](stories/new-wolf-world/README.md) |

Add every new story as its own folder under `stories/`. Do not place unrelated story material in the New Wolf World folder.

## How the repository is organized

```
stories/
  README.md                       # All-story index and rules
  _template/                      # Copy this for each new story
  new-wolf-world/                 # One independent story/series
    README.md                     # Story bible and canon
    characters/
    world/
    arcs/
    episode-01/
      EPISODE.md
      prompts/
      assets/
      scripts/
      production/
      review/
assets/                           # Shared channel-wide assets only
prompts/                          # Global reusable prompt guidance
production/                       # Cross-project workflow and standards
releases/                         # Cross-story release calendar / archive
```

Each story owns its story-specific assets, prompt history, scripts, and continuity. The root `assets/` folder is only for channel-level items such as branding, title cards, and common production overlays.

## Story and episode IDs

- Story IDs are short, stable identifiers such as `NWW`.
- Episode IDs use `STORYID-EP###`, for example `NWW-EP001`.
- Arc IDs use `STORYID-ARC##`, for example `NWW-ARC01`.
- Asset IDs use `STORYID-CHAR-###`, `STORYID-ENV-###`, or `STORYID-PROP-###`.
- Never reuse an ID, even if an episode or asset is cancelled.

## Production status vocabulary

`idea` → `development` → `assets-in-progress` → `ready-to-generate` → `generating` → `editing` → `review` → `approved` → `scheduled` → `released`.

Use `on-hold` or `cancelled` when appropriate. A written plan is not proof that an asset has been generated, a video edited, or a release published.

## Production principles

- One folder per story; one folder per episode.
- Keep approved canon separate from drafts and experiments.
- Save the exact prompt, model, settings, reference assets, and output for every generation attempt.
- Track each clip and asset independently, then track the assembled episode.
- Record actual publication URLs and dates. Do not mark a video released without evidence.
- Large video files should use Git LFS or external storage; commit a manifest with filename, checksum, dimensions, duration, and storage location.
- Never commit API keys, credentials, or private account data.

## Start here

- [All stories and story creation rules](stories/README.md)
- [New story template](stories/_template/README.md)
- [Production workflow](production/WORKFLOW.md)
- [Production status board](production/STATUS-BOARD.md)
