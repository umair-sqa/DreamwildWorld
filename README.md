# DreamwildWorld

**DreamwildWorld is a multi-story video universe and production-tracking repository.** It manages several independent fantasy, mythology, creature, and cinematic short-form stories. Each story has its own canon, characters, episodes, assets, prompts, and release history.

A story can be a standalone short or grow into a series. Stories remain independent unless a crossover is explicitly approved.

## Story catalogue

| Story ID | Story / series | Status | Entry point |
|---|---|---|---|
| NWW | New Wolf World: The Exiled Alpha | Short 01 battle preview in pre-production; nothing released | [Story folder](stories/new-wolf-world/README.md) · [Video index](stories/new-wolf-world/VIDEO-INDEX.md) |

## Repository structure

```
stories/
  README.md
  _template/
  new-wolf-world/
    README.md
    episode-01/
assets/             # Channel-wide assets only
prompts/            # Global prompt guidance
production/         # Cross-project workflow and standards
releases/           # Channel-wide release tracking
```

Every new story gets its own folder under `stories/`. Story-specific characters, world rules, prompts, assets, scripts, and releases stay inside that folder.

## IDs

- Story: `NWW`
- Episode: `NWW-EP001`
- Arc: `NWW-ARC01`
- Assets: `NWW-CHAR-001`, `NWW-ENV-001`, `NWW-PROP-001`

Never reuse IDs.

## Status vocabulary

`idea` → `development` → `assets-in-progress` → `ready-to-generate` → `generating` → `editing` → `review` → `approved` → `scheduled` → `released`.

Use `on-hold` or `cancelled` where appropriate. A written plan is not proof that a video was generated or published.

## Start here

- **Making or editing a video:** open that story's video index first (New Wolf World: [VIDEO-INDEX.md](stories/new-wolf-world/VIDEO-INDEX.md)). It names the one current document for each video; files in `_superseded/` folders are history only.
- [All stories and creation rules](stories/README.md)
- [New story template](stories/_template/README.md)
- [Production workflow](production/WORKFLOW.md)
- [Production status board](production/STATUS-BOARD.md)
