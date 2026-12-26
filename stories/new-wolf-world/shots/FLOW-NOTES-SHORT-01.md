# Short 01 in Google Flow: what changed from the specs

**Written:** 2026-12-27, after the first full draft of Short 01 was made in Google Flow (project "Dec 27 - 00:42", scenes "Short 01 - The Exile (draft cut)" and "Short 01 - The Exile (narrated draft)"). These notes apply to every Short made in Flow.

## Limits found in Flow

| Limit | What it means for the specs |
|---|---|
| Veo 3.1 Lite in Flow makes clips of 8 seconds, not 10. | Every prompt was pasted with "Create an 8-second" in place of its own length. Planned 10 s shots lose 2 s, so Short 01 ran 1:49, not 2:15. |
| Uploads are cut to the first 30 seconds and must be under 100 MB. | A finished video longer than 30 s has to go back into Flow as parts of 30 s or less, joined in a scene. |
| A scene cannot take a separate audio track. | Narration was mixed into the picture outside the scene and uploaded as video parts, cut where no one speaks. |

## What worked

- **Start frames first.** Shots that used only the reference images as "ingredients" came out painted and semi-realistic, not cel-shaded anime. Making a free anime still for each shot first (Nano Banana, with the battle keyframe and the eye reference as references) and then animating it in Frames mode kept the style.
- **Continuity frames.** Shots 04, 05 and 12 started on the real last frame of the shot before, as the specs say. This held the look and the position of the wolf.
- **Narration.** The 11 lines in the specs were read by the vidIQ voice George (warm British storyteller) and placed at: 0.5, 18.5, 25.0, 32.5, 40.6, 47.0, 71.0, 78.8, 90.5, 93.0 and 103.5 seconds of the 1:49 cut.

## What went wrong, and the fix to use next time

| Problem | Shots | Fix in the prompt |
|---|---|---|
| A wolf stood or walked on its hind legs, or grew a human chest and arms. | C02 (slightly), C03 first take, S01-05 first take, S01-06 after 1.3 s | Add: "Both wolves are always on four legs like real wolves; no human body, no arms or hands, no humanoid or bipedal form at any moment." |
| The white wolf from the eye reference appeared in black-wolf-only shots. | S01-07 start frame | Do not use the eye reference picture as an ingredient for a shot with one wolf; describe the eyes in words. |
| The eye turned into a blue iris after the stars brightened. | S01-12 after 4 s | Keep the shot to 4 s, or repeat "no coloured iris, no white sclera" in the action. |
| The black wolf faded away mid-shot. | S01-16 first take | Add: "He stays fully visible the whole time; he never fades, dissolves or vanishes." |

## Trims used in the 1:49 cut

C01 to 7.4 s; S01-06 to about 1.1 s; S01-07 to 5.5 s; S01-12 to 4 s; S01-14 to 5 s; S01-16 to 5.8 s. All other shots run their full 8 s.

## Credits

270 Flow credits for Short 01 (100 of them on the first batch of painted-style shots that was thrown away) and 14 vidIQ credits for the narration.
