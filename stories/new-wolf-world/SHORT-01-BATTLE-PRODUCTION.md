# The Exile — battle preview creative spec (current)

**Video:** NWW-EP01 battle preview, the first 30 seconds of Short 01 "The Exile" and a standalone teaser  
**Status (2026-12-26):** references stored; no approved footage. See [production status](episode-01/production/BATTLE-PRODUCTION-STATUS.md).  
**Index of current documents:** [VIDEO-INDEX.md](VIDEO-INDEX.md)  
**Editor's working document:** [EDITOR-HANDOFF-BATTLE-PREVIEW.md](episode-01/production/EDITOR-HANDOFF-BATTLE-PREVIEW.md)

This file defines what the preview shows and sounds like. The editor handoff turns it into a timeline, cue sheet and export checklist. The three clip prompts are the exact text for generation.

> **Changed on 2026-12-26.** This spec now uses the grounded asteroid-plateau staging and the cel-shaded anime look from the 2026-12-23 Clip 1 redesign. The earlier floating, no-ground staging in this file is retired, along with the empty void plate and floating opening frame as generation inputs.

## Format

- 30 seconds, three Gemini clips of 10 seconds each (Gemini's limit is 10 seconds per generation).
- 9:16 vertical, 1080 × 1920, 24 fps, H.264 / AAC.
- Original hand-drawn 2D anime look: clean ink lines, flat cel shadows, strong key poses, selective speed lines.
- No music anywhere. No text, logos or subtitles inside generated footage.

## Characters

Both wolves are colossal quadrupeds of the same scale. Neither takes a humanoid form.

- **Black wolf (the creator):** charcoal-black fur, one small soft star on the forehead, natural white and pale-gold starlight embedded along the spine and shoulders, subtle indigo nebula wisps in mane and tail. No gold lines, constellation patterns or amber irises.
- **White wolf (design proposed, approval pending):** ivory-white fur, silver-blue rim light, no markings or armour.
- **Eyes, both wolves:** entirely pitch-black with exactly seven white rank stars per eye: one brightest central star; three smaller inner stars at 12, 4 and 8 o'clock; three outer stars at 2, 6 and 10 o'clock at a larger radius. No visible rings, lines, coloured iris or white sclera. The [eye close-up](episode-01/assets/cosmic-wolves-seven-star-eyes.png) governs when stars are too small to read.
- Damage on the black wolf after defeat: disheveled fur and a dimmed aura only. No gore.
- Rank, stage, motives and the terms of exile are never stated or shown. The aura colours below are visual identifiers, not power-system rules.

## Setting

A solid, cracked asteroid plateau with jagged rock spires, under a deep navy starfield with violet and cyan nebula and sparse floating rocks. The wolves' paws touch the ground in every grounded shot. The plateau has an edge that drops into open darkness; the black wolf goes over it in Clip 3.

Auras: black wolf indigo-violet, white wolf silver-cyan. Shockwaves crack stone and throw dust and debris; they do not destroy galaxies.

## The three clips

| Clip | Time | What happens | Narration | Sound |
|---|---|---|---|---|
| 1 — The Charge | 00:00–00:10 | From the grounded keyframe, the black wolf digs in and bursts into a gallop; the white wolf countercharges a beat later. Side tracking shot of real four-leg footfalls, then a wide three-quarter as the distance closes. Both pounce. **End a fraction before contact.** | "When the black Cosmic Wolf was challenged, the heavens became their battlefield." | Snarls, heavy footfalls, snapping stone, wind rush, low ambience. A beat of silence at the pounce. |
| 2 — The Clash | 00:10–00:20 | Starts on Clip 1's real last frame. Shoulder-to-shoulder impact, both land and skid back gouging rock, a short readable claw exchange (alternating, never mirrored), then they break apart and plant their paws as their auras surge and loose stones lift off the ground. | None by default. "Neither yielded." only if a clean gap opens between impacts. | Heavy impact, roars, claws on stone, skids, rising energy crackle. |
| 3 — The Fall | 00:20–00:30 | Starts on Clip 2's real last frame. Final short charge, aura-wrapped collision, one decisive shockwave across the plateau, brief near-silence. The black wolf is thrown back, tumbles across the rock and over the edge into darkness. The white wolf stands upright. Hold on the black wolf's receding silhouette. | "When the battle ended, the black wolf had fallen. His exile had begun." | Explosive impact, falling debris, fading rumble, then silence. |

The exact generation text is in the clip prompts: [Clip 1](episode-01/production/CLIP-01-ANIME-ACTION-PROMPT.md), [Clip 2](episode-01/production/CLIP-02-ANIME-ACTION-PROMPT.md), [Clip 3](episode-01/production/CLIP-03-ANIME-ACTION-PROMPT.md). Clip 1's prompt was written on 2026-12-23 after three earlier tests were rejected. Clips 2 and 3 are new drafts written on 2026-12-26 to match it and have not been generated yet.

## References for generation

Upload in this order of priority, as many as the Gemini mode accepts:

1. [Grounded anime keyframe](episode-01/assets/clip-01-anime-grounded-keyframe.jpg) as Clip 1's first frame and the style anchor.
2. [Seven-star eye close-up](episode-01/assets/cosmic-wolves-seven-star-eyes.png) as the identity reference for both wolves.
3. [Black wolf full body](episode-01/assets/black-cosmic-wolf-reference.png) and [white wolf full body](episode-01/assets/white-cosmic-wolf-reference.png), if there is room.

For Clips 2 and 3, the first frame is the actual last frame of the approved previous clip. Never generate those continuity frames separately before the footage exists.

**Do not upload** `clip-01-opening-confrontation.png` (floating confrontation) or `cosmic-battlefield-background.png` (empty void plate). They belong to the retired floating staging.

## Audio rules

- No background music, singing or score.
- Narration is a mythic, measured voice, recorded separately at a natural pace, mixed clearly above effects. Clip 2 belongs to combat sound.
- Space sound is stylised cinematic sound design.
- If Gemini's own audio contains music, voices or singing, mute it and rebuild the effects in the edit.

## Approval gate

Do not call any clip or the final cut approved until it has been watched in motion, start to finish. Check eye identity, anatomy, grounded contact, screen direction (black left, white right until a motivated camera move), readable impacts, the black wolf's defeat, audio sync, and that there is no music or unwanted text.
