# Stories — Master Index

This folder contains all independent DreamwildWorld story projects.

## Current story catalogue

| Story ID | Story / series | Format / genre | Status | Story folder |
|---|---|---|---|---|
| NWW | New Wolf World: The Exiled Alpha | Cosmic fantasy / mythology shorts | Short 01 battle preview in pre-production; nothing released | [new-wolf-world](new-wolf-world/README.md) · [video index](new-wolf-world/VIDEO-INDEX.md) |

Update this table whenever a story is created, paused, renamed, or completed.

## Rules for adding a story

1. Copy the `_template/` folder and rename it with a lowercase kebab-case slug.
2. Assign a unique short Story ID. Add it to this index and the root README.
3. Write a story bible before building episode folders.
4. Keep characters, world rules, locations, visual references, and story canon inside that story's folder.
5. Give each episode its own brief, clips, prompts, asset manifest, script, edit plan, and review checklist.
6. Keep a `VIDEO-INDEX.md` in the story folder that names the one current document for each video. When a direction changes, update the index and move the replaced files into an `_superseded/` folder with a banner in the same change.
7. Track release status separately from generation and editing status.
8. Never assume one story shares characters, lore, world rules, or continuity with another story. A crossover requires an explicit story decision.

## Story lifecycle

- **Idea:** premise captured, not yet approved for production.
- **Development:** story bible, tone, visual identity, and initial arc are being developed.
- **Pre-production:** episode plan, shot list, prompts, and assets are prepared.
- **Production:** generation and editing are in progress.
- **Active:** at least one episode is approved or released and the story is continuing.
- **On hold:** no active production.
- **Completed:** story has a planned and delivered ending.
- **Cancelled:** project intentionally stopped.

## Recommended story folder structure

```
story-slug/
  README.md                 # Story bible / canon
  characters/               # Character profiles and visual identity
  world/                    # World rules, locations, maps, lore
  arcs/                     # Multi-episode story arcs
  assets/                   # Story-wide approved reference assets
  episodes/
    episode-001/
      EPISODE.md
      clips/
      prompts/
      assets/
      scripts/
      production/
      review/
  releases/
    RELEASE-LOG.md
  drafts/                   # Unapproved concepts and alternate versions
```

The existing New Wolf World pilot currently uses an earlier `episode-01/` path. Keep its links intact; future episodes may use the numbered `episodes/episode-###/` convention.
