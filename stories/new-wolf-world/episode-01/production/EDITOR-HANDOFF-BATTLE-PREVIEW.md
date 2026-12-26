# Editor handoff — Cosmic Wolves battle preview (30 s)

**Video:** NWW-EP01 battle preview. It is a standalone 30-second teaser and also the first 30 seconds of Short 01 "The Exile".  
**Written:** 2026-12-26. This is the one document an editor needs. If anything elsewhere disagrees, this file and [VIDEO-INDEX.md](../../VIDEO-INDEX.md) win.  
**Creative spec:** [SHORT-01-BATTLE-PRODUCTION.md](../../SHORT-01-BATTLE-PRODUCTION.md)

## 1. Where things stand

| Item | State on 2026-12-26 |
|---|---|
| Story, characters, eye design | Locked |
| Style anchor (grounded anime keyframe) | Ready |
| Clip 1 prompt | Ready, not yet regenerated with the keyframe |
| Clip 2 and Clip 3 prompts | Drafted, not generated |
| Approved footage | **None.** Three earlier Clip 1 tests were rejected (floating, mirrored action, static camera, wrong eyes). |
| Narration recording | Not recorded |
| Sound effects | Not gathered |
| Final export | Not made |

**You can start now:** project setup, sound effects library, narration recording, caption style, and a stills animatic using the keyframe.  
**Blocked until footage exists:** final assembly, sync, mix and export.

## 2. Files

**Use:**

| File | Use it for |
|---|---|
| [clip-01-anime-grounded-keyframe.jpg](../assets/clip-01-anime-grounded-keyframe.jpg) | Clip 1 first frame; style anchor for the whole preview |
| [cosmic-wolves-seven-star-eyes.png](../assets/cosmic-wolves-seven-star-eyes.png) | Identity check for both wolves' eyes in every clip |
| [black-cosmic-wolf-reference.png](../assets/black-cosmic-wolf-reference.png) | Black wolf identity sheet |
| [white-cosmic-wolf-reference.png](../assets/white-cosmic-wolf-reference.png) | White wolf identity sheet (design still proposed) |
| [Clip 1 prompt](CLIP-01-ANIME-ACTION-PROMPT.md), [Clip 2 prompt](CLIP-02-ANIME-ACTION-PROMPT.md), [Clip 3 prompt](CLIP-03-ANIME-ACTION-PROMPT.md) | Exact generation text |
| [BATTLE-PRODUCTION-STATUS.md](BATTLE-PRODUCTION-STATUS.md) | Record every attempt and approval here |

**Do not use:** `clip-01-opening-confrontation.png`, `cosmic-battlefield-background.png` (retired floating staging), anything in `episode-01/_superseded/`, the Kling 4.5 prompts, or any music.

## 3. Project settings

- Sequence: 1080 × 1920, 9:16, **24 fps**, square pixels, progressive.
- Audio: 48 kHz, stereo.
- Tracks: V1 footage; V2 captions; A1 narration; A2 impacts and foley; A3 ambience. No music track.
- If a Gemini clip comes out at a lower resolution or a different frame rate, scale it to fill 1080 × 1920 without stretching, and conform it to 24 fps. Note the original specs in the status log.

## 4. Timeline (shot by shot)

Times are for the assembled 30-second cut. Clip-internal times follow each clip prompt.

| Cut time | Clip / shot | Picture | Edit note |
|---|---|---|---|
| 00:00.0–00:02.0 | C1 shot 1 | Low angle from the keyframe: black wolf digs claws in and explodes into a gallop; white countercharges a beat later | Open on the first frame, no fade in. The hook is the burst of motion. |
| 00:02.0–00:05.0 | C1 shot 2 | Side tracking: black at full gallop, four-leg footfalls, dust | |
| 00:05.0–00:08.0 | C1 shot 3 | Wide three-quarter: both sprint, distance closing | |
| 00:08.0–00:10.0 | C1 shot 4 | Both pounce; end a fraction before contact | **Cut on action** into C2 at the last frame before contact. |
| 00:10.0–00:11.5 | C2 shot 1 | Shoulder impact, dust ring | C2 starts on C1's last frame. If C2 holds that frame for 1–3 frames, trim them so motion is continuous. |
| 00:11.5–00:14.0 | C2 shot 2 | Both land and skid back, claws gouging rock | |
| 00:14.0–00:17.0 | C2 shot 3 | Claw exchange: black swipes, white ducks and counters, black stumbles and recovers | |
| 00:17.0–00:20.0 | C2 shot 4 | They break apart, plant paws, auras surge, stones lift | Cut into C3 on its matching first frame. |
| 00:20.0–00:22.0 | C3 shot 1 | Final charge | Trim any held first frames as above. |
| 00:22.0–00:23.5 | C3 shot 2 | Head-on collision, one shockwave, brief flash | No added flash or strobe in the edit. |
| 00:23.5–00:24.5 | C3 shot 3 | Dust hangs; stillness | Let it breathe. |
| 00:24.5–00:27.0 | C3 shot 4 | Black thrown back, slides over the edge; white stands | |
| 00:27.0–00:30.0 | C3 shot 5 | Hold on black's silhouette falling into the dark | End on the held image; cut to black on the last frame, no end card in the teaser. |

If a generated clip runs short or long, keep the three-act shape (charge / clash / fall) and the two cut-on-action joins, and let the total land between 28 and 32 seconds.

## 5. Narration

Voice: mythic and measured, at a natural pace. Record each line separately with a little room tone either side. Never speed a line up to fit; extend a hold instead.

| Place at | Line | Words | Approx. length |
|---|---|---:|---:|
| 00:00.5–00:06.0 | "When the black Cosmic Wolf was challenged, the heavens became their battlefield." | 13 | 5–5.5 s |
| 00:17.0–00:18.0 (optional) | "Neither yielded." | 2 | 1 s |
| 00:24.0–00:29.5 | "When the battle ended, the black wolf had fallen. His exile had begun." | 13 | 5–5.5 s |

- Line 1 must finish before the pounce at 00:08 so the pounce lands in near silence.
- Use "Neither yielded." only if it sits in a clear gap between impacts. Leave it out if it masks any hit.
- Line 3 starts in the stillness after the shockwave and ends with half a second of silence before the cut.

## 6. Sound cues

All effects must be original or properly licensed. No music, choir, score or singing anywhere. If Gemini's own audio has music or voices in it, mute that track entirely and rebuild from the library.

| Time | Cue | Track |
|---|---|---|
| 00:00.0 | Low cosmic ambience bed starts (runs to 00:30, dips at 00:23.5) | A3 |
| 00:00.0–00:01.0 | Claws digging into stone, low snarl (black) | A2 |
| 00:01.0–00:08.0 | Heavy galloping footfalls building in speed, both wolves; snapping stone; wind rush | A2 |
| 00:08.0–00:10.0 | Pounce: one big push-off thud, then the effects drop to near silence | A2 |
| 00:10.0 | Heavy shoulder impact, the biggest hit so far | A2 |
| 00:11.5–00:14.0 | Claw scrape and skid on rock, grit spray | A2 |
| 00:14.0–00:17.0 | Swipe whoosh, dodge, shoulder hit, snarls and a roar | A2 |
| 00:17.0–00:20.0 | Rising energy crackle, small stones rattling | A2 |
| 00:20.0–00:22.0 | Pounding footfalls, crackle peaks | A2 |
| 00:22.0 | Explosive collision and shockwave, stone cracking outward | A2 |
| 00:23.5–00:24.5 | Near silence: only faint settling dust | A2/A3 |
| 00:24.5–00:27.0 | Body tumbling on rock, claws scraping at the edge, falling debris | A2 |
| 00:27.0–00:30.0 | Low rumble fading out to silence | A2/A3 |

Mix: narration clearly above effects (duck effects 4–6 dB under each line); impacts loud but not clipping; keep the two silences. Target about −14 LUFS integrated, true peak at or below −1 dBTP.

## 7. Captions

- Burn in captions for the narration lines only, timed to the voice. No captions for sound effects.
- Large, high-contrast, readable on a phone. Keep them in the middle third of the frame, clear of the YouTube Shorts buttons on the right and the title and description area at the bottom.
- No title card in the teaser. Keep wolves' faces and the impacts out of the bottom fifth of the frame where the interface covers them.

## 8. Generating the missing footage

Generate one clip at a time and approve it before starting the next, because each clip starts on the last frame of the one before.

1. In Gemini, open video mode, set portrait 9:16, and keep each generation at 10 seconds or less.
2. Upload the files listed at the top of that clip's prompt. Paste the prompt text below its line.
3. Download the original file at the best quality offered. Name it as in [File naming](#file-naming).
4. Watch the whole clip in motion and check it against the checklist in section 10. A good still frame is not enough.
5. Record the attempt in [BATTLE-PRODUCTION-STATUS.md](BATTLE-PRODUCTION-STATUS.md): date, file name, prompt used, files uploaded, and approved or rejected with the reason.
6. If approved, extract its last frame (below) and use it as the next clip's first frame.
7. If rejected, change one thing at a time (usually the prompt's action lines), regenerate, and log it.

### Extracting a last frame

```
ffmpeg -sseof -1 -i NWW-EP01-C01-v03.mp4 -update 1 -q:v 1 NWW-EP01-C01-lastframe.png
```

Check that the PNG is the true final frame (black and white wolves a small gap apart for Clip 1; both braced with auras up for Clip 2) before uploading it.

### File naming

| File | Name | Where |
|---|---|---|
| Generated clip attempts | `NWW-EP01-C01-v01.mp4`, `-v02`, … (C02, C03 likewise) | Keep every attempt locally in `renders/` (ignored by git) |
| Approved source clips | Same name as the approved attempt | Commit to `stories/new-wolf-world/episode-01/clips/` |
| Continuity frames | `NWW-EP01-C01-lastframe.png`, `NWW-EP01-C02-lastframe.png` | `episode-01/clips/` |
| Narration takes | `NWW-EP01-VO-L1-take##.wav`, `-L2-`, `-L3-` | `episode-01/audio/` |
| Master | `NWW-EP01-battle-preview-master-v##.mp4` | `episode-01/exports/` |

## 9. Export

- MP4, H.264 (High profile), 1080 × 1920, 24 fps constant, about 8–12 Mbps.
- AAC-LC, 48 kHz, stereo, 320 kbps.
- No watermark, letterbox, borders or end card in the teaser.
- Keep a clean master and a platform copy. Watch the platform copy start to finish on a phone before approval.

## 10. Review checklist

Every clip, and then the full cut:

- [ ] Eyes match the seven-star close-up (pitch black, 1 + 3 + 3 white stars, no rings, iris or sclera) wherever they are big enough to read
- [ ] Black wolf: charcoal fur, forehead star, spine starlight, no gold lines or amber eyes
- [ ] White wolf: ivory fur, no markings or armour
- [ ] Paws touch the ground; real weight and footfalls; no floating or drifting
- [ ] Actions alternate and read clearly; nothing mirrored
- [ ] Black left, white right until a motivated camera move
- [ ] No extra wolves, limbs, humanoid forms or changing faces
- [ ] No beams or projectile blasts; auras stay on the bodies
- [ ] No gore; the black wolf's defeat is clear
- [ ] No music, singing or generated voices; no text, logos or subtitles in the footage
- [ ] Joins at 00:10 and 00:20 are continuous, with no frozen or doubled frames
- [ ] Narration clear over effects; silences kept
- [ ] Total length 28–32 s; final export watched on a phone
