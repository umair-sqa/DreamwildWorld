# Prompt guide

How to write a generation prompt for any DreamwildWorld story. Tool limits (clip length, inputs, aspect ratio) are in [production/TOOLS.md](../production/TOOLS.md).

## The rule: one prompt, one shot

Prompt a single shot, not a story. Each shot gets one main action and one camera movement. If a prompt needs "and then" twice, split it into two clips.

Exception: a deliberate multi-shot generation in a model that supports it. Number each shot and give each its own camera move.

## What to include

| Part | Question it answers | Example |
|---|---|---|
| Subject | Who or what, exactly? | The character's identity block, pasted in full |
| Action | What is the one thing that happens? | Slowly raises his head |
| Setting | Where and when? | Above a newborn star system in deep space |
| Camera | Which shot type and which one movement? | Wide low-angle shot, slow pull back |
| Light and colour | What is the light source and palette? | Warm golden sunlight from below, violet nebula |
| Style | What should it look like? | Cinematic, realistic cosmic VFX |
| Audio | Which ambience, effects or music? | Low rumble, one distant chime, no speech |
| Ending | What is the final frame? | Holds still, eyes glowing, centred |

Not every shot needs every part. Subject, action, camera and ending matter most.

## Template: text to video

```
[Identity block, word for word]. [One action].
Setting: [place, time, atmosphere].
Camera: [shot type], [one movement], [speed].
Light and colour: [source, palette].
Style: [the story's style line].
Audio: [ambience, effects, music, or "no speech"].
Ends on: [final frame].
No text, captions, logos, watermark or borders.
```

## Template: image to video

The image already fixes the look, so describe the movement only. Describing the picture again can conflict with it.

```
[What moves, and how]. [What stays still].
Camera: [one movement], [speed].
Audio: [ambience, effects].
Ends on: [final frame, or "matches the end frame"].
Keep the design, colours and composition of the start frame.
```

## Keeping characters and worlds consistent

1. Write one **identity block** per character: species or build, colours, eyes, markings, clothing, posture. Keep it in the story's `characters/` folder or asset manifest.
2. Paste the block **unchanged** into every prompt for that character. A small wording change, such as a different colour word, can produce a different design.
3. Approve one clean reference image (neutral pose, plain background) before generating video. Attach it wherever the mode allows.
4. For adjoining clips, use the approved last frame of one clip as the start frame of the next.
5. State exact counts: "exactly three planets", not "planets".
6. "The same wolf as before" means nothing in a separate generation. Describe him again.

### Example identity block: Galaxy Wolf, True Form

Built from the approved visual identity lock in the Episode 01 asset manifest:

```
A colossal, majestic wolf with dark charcoal-black fur, bright golden-amber
eyes, and restrained luminous constellation markings through the fur, with
nebulae and galaxies flowing around his silhouette. Ancient, controlled posture.
```

## Camera words

- **Framing:** extreme wide, wide, medium, close-up, extreme close-up
- **Angle:** eye level, low (makes the subject powerful), high (makes it small), bird's-eye
- **Movement:** static, push in, pull back, pan, tilt, tracking, crane, orbit

For scale reveals, pull back or tilt up slowly and keep the subject still.

## Dialogue and unwanted text

- If a character speaks, name the speaker and keep the line short enough for the clip.
- Subtitles may appear unasked. For Veo, one published guide suggests a colon before the line instead of quotation marks. A Kling 4.5 guide uses quotation marks. Test per tool.
- Record series narration separately and add it in the edit, so the voice stays the same across clips.

## When a clip fails

Change **one thing** per retry, otherwise you cannot tell what fixed it.

| Problem | Try first |
|---|---|
| Character changes | Attach the reference image; check the block was pasted unchanged |
| Too much happens, or it morphs | Cut to one action; split the shot |
| Camera is chaotic | Keep one movement, add "slow, steady" |
| Extra objects appear | State exact counts; remove vague words such as "epic scene" |
| Jump between clips | Reuse the last frame as the next start frame |
| Ending is missing | Add an end frame, or describe the final frame explicitly |

If three focused retries fail, redesign the shot, then log it in [lessons.md](../lessons.md).

## Attempt log

Keep one row per generation in the episode's `prompts/` folder.

| Date | Clip ID | Tool / model | Mode | Length | Ratio | References | Change since last try | Output file | Verdict |
|---|---|---|---|---:|---|---|---|---|---|

## Sources

- [Veo 3: A Detailed Prompting Guide](https://medium.com/google-cloud/veo-3-a-detailed-prompting-guide-867985b46018) (read in full)
- [Kling 4.5 Preview tutorial](https://computingforgeeks.com/how-to-access-kling-4-5-preview/) (tested on Higgsfield, not Kling's own site)
- Search excerpts only: [Master the Art of Veo 3 Prompting](https://medium.com/@Micheal-Lanham/master-the-art-of-veo-3-prompting-your-complete-guide-to-ai-video-creation-6de75fa5780a), [How to Use Gemini Veo to Make Full Cartoons](https://medium.com/@rabbieinhorn/how-to-use-gemini-veo-to-make-full-cartoons-c91fdb825f40), [How to Turn AI Images Into Cinematic Videos](https://medium.com/@inchristiely/how-to-turn-ai-images-into-cinematic-videos-the-6-step-system-that-actually-sells-fcacf9034057)

The retry table and three-retry limit are working practice for this repo, not taken from a source.
