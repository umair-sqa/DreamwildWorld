# New Wolf World — shot-by-shot specs

**Written:** 2026-12-26. **Index of current documents:** [VIDEO-INDEX.md](../VIDEO-INDEX.md)

Every scene in every New Wolf World Short is written here as numbered shots that an AI video tool can follow line by line. One shot is one generation of 10 seconds or less.

| File | Video | Shots | Runtime | State |
|---|---|---:|---:|---|
| [SHORT-01-THE-EXILE.md](SHORT-01-THE-EXILE.md) | Short 01 — The Exile (battle preview is shots 01–03) | 16 | 2:15 | Battle shots ready/drafted; shots 04–16 first draft |
| [SHORT-02-A-WORLD-FORGED.md](SHORT-02-A-WORLD-FORGED.md) | Short 02 — A World Forged in the Void | 19 | 2:30 | First draft |
| [SHORT-03-THE-GIFT.md](SHORT-03-THE-GIFT.md) | Short 03 — The Gift of the Creator | 21 | 2:30 | First draft |
| [SHORT-04-THE-PACK.md](SHORT-04-THE-PACK.md) | Short 04 — The Pack He Never Knew He Created | 20 | 2:29 | First draft |

Short 01 has been made once in Google Flow as a narrated draft. What Flow changed, and the prompt fixes to use next time, are in [FLOW-NOTES-SHORT-01.md](FLOW-NOTES-SHORT-01.md). Shorts 02 to 04 have not been generated, and every first-draft shot and narration line still waits for Umair's approval.

## What every shot contains

Each shot has the same fields, in the same order:

1. **Time in the Short** and **length** (10 seconds at most).
2. **Story beat** from the [Shorts plan](../YOUTUBE-SHORTS-PRODUCTION-PLAN.md).
3. **Setting**: the place, described so it can be drawn.
4. **Time of day / light source**: on a planet, the time of day; in space, which light the scene has.
5. **In frame**: which characters appear, by name.
6. **First frame to upload**: either "new shot" or the real last frame of the approved previous shot.
7. **References to upload**: the exact asset files.
8. **Camera**: framing and movement, and whether there are cuts.
9. **Lighting**.
10. **Sound**: effects to add in the edit.
11. **Narration**: the exact line, word count and start time. It is recorded separately and never generated.
12. **Action, in order**, timed in seconds.
13. **Placeholder** note, where a visual is not approved yet.
14. **Paste into the generator**: one self-contained prompt with the setting, full character descriptions, timed action, camera, lighting, sound and style rules. Paste it alone; it does not depend on any other text.
15. **Save as**: the file name for the result.

## How to generate a Short

1. Read the file's "Do not show or say" line first.
2. Generate the shots in order. For a shot whose first frame is "the real last frame of the approved previous shot", extract that frame first:
   ```
   ffmpeg -sseof -1 -i NWW-S01-04-v02.mp4 -update 1 -q:v 1 NWW-S01-04-lastframe.png
   ```
3. In Gemini video mode, set portrait 9:16, upload the first frame (if any) and the listed references, and paste the prompt.
4. Watch the result in motion. Check it against the action lines, the camera line and the [review checklist](../episode-01/production/EDITOR-HANDOFF-BATTLE-PREVIEW.md#10-review-checklist).
5. Log it in that episode's production status file: date, file, prompt, uploads, approved or rejected and why.
6. If rejected, change one thing (usually the action lines), regenerate and log again.

## Rules shared by every shot

- No music anywhere. No narration, voices or singing inside generated clips.
- Original hand-drawn 2D anime look: clean ink lines, flat cel shadows, strong key poses. The [grounded keyframe](../episode-01/assets/clip-01-anime-grounded-keyframe.jpg) is the style anchor.
- Both Cosmic Wolves: pitch-black eyes with exactly seven white stars (1 + 3 + 3), as in the [eye close-up](../episode-01/assets/cosmic-wolves-seven-star-eyes.png). Never more or fewer.
- Black wolf: charcoal fur, one forehead star, embedded spine starlight, indigo nebula wisps. Never gold lines or amber eyes.
- Fights are grounded on solid rock. Other void scenes may be set in open space.
- No text, logos or subtitles inside footage. Captions are added in the edit.
- 9:16, 1080 × 1920, 24 fps in the final edit.

## Stand-ins that need Umair's approval

These visuals are not designed yet. The shots use a plain stand-in so they can be generated, and each affected shot says so.

| Item | Asset ID | Stand-in used | Shots |
|---|---|---|---|
| White wolf design | NWW-CHAR-002 | Current proposed reference | S01-01 to S01-04 |
| Smaller resting form | NWW-CHAR-004 | Same wolf at the size of a large ordinary wolf | S04-04 to S04-20 |
| Humans | NWW-CHAR-005 | Plain mixed group in simple hand-made clothes | Short 03, Short 04 |
| Wildlife | NWW-CHAR-006 | Deer, rabbits, wild horses, small birds | Short 03, Short 04 |
| Humans' home world | NWW-ENV-008 | Plain rural village of stone and wood huts | S03-07 to S03-09 |
| Storage space | NWW-VFX-001 | Small rippling dark opening by his shoulder | S02-08, S02-09, S03-01 |
| Forging energy and blacksmith look | NWW-VFX-002, -003 | His aura and paw strikes only; no beams or tools | S02-11, S02-12 |
| Bringing the humans | — | A starlight wipe | S03-10 |
| Energy gift | NWW-VFX-007 | Starlight motes sinking into sleepers | S03-13, S03-14 |
| Memory erasure | NWW-VFX-008 | A mist-like shimmer over faces | S03-19 |
| Shrinking | NWW-VFX-010 | Starlight drawing inward as he shrinks | S04-04 |
| Pack bond | NWW-VFX-011 | Faint, nearly invisible starlight threads | S04-13 to S04-15 |

## Narration length

The drafts use about 105–165 narration words per Short, which is lighter than the Shorts plan's 260–310 words. That leaves the picture and the silences room to carry the story, as the plan asks. If Umair wants fuller narration, add lines to shots that have none rather than speeding up existing ones.
