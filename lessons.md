# Lessons Learned

A running record of mistakes, surprises, production failures, and improvements from making DreamwildWorld videos.

**Purpose:** Turn every mistake into a repeatable improvement. Add an entry whenever something fails, causes rework, produces inconsistent results, or teaches us a better workflow.

This file is shared across all DreamwildWorld stories. Story-specific canon and continuity decisions belong in that story's bible; production lessons that apply across projects belong here.

## How to record a lesson

- Be specific about what happened. Avoid vague notes such as "the prompt was bad."
- Record the actual cause when known. If the cause is uncertain, mark it as unconfirmed.
- Explain the impact: wasted generations, editing rework, inconsistent visuals, lost assets, or delayed release.
- Write a prevention rule that can be followed next time.
- Add a date and link to the relevant story, episode, prompt, or asset when possible.
- Do not blame a tool without evidence. Distinguish a confirmed limitation from an assumption or one-off failure.

## Lessons recorded so far

### LSN-001 — Check the video tool's accepted input format before preparing a production package

**Date:** 2026-12-21  
**Project:** DreamwildWorld video production  
**Category:** Tool compatibility / pre-production  
**Status:** Process rule established

**What happened**

A storyboard and asset package was prepared in a format that Kling would not accept as a direct input.

**Impact**

The package had to be reconsidered and the workflow simplified before generation could proceed.

**Lesson**

A well-organized storyboard or ZIP archive is not automatically a valid input format for a video-generation tool. The accepted inputs depend on the specific tool, mode, and current interface.

**Prevention rule**

Before preparing or exporting assets, check the exact input requirements of the selected Kling mode. Prepare only the files and fields it accepts. Keep the full production documentation in GitHub, but provide the generator with its supported inputs.

---

### LSN-002 — Prefer a small, clear reference set over an unnecessarily complex upload package

**Date:** 2026-12-21  
**Project:** DreamwildWorld video production  
**Category:** Asset preparation  
**Status:** Working approach; validate per tool and mode

**What happened**

The initial approach bundled extensive instructions and assets together. It became clear that a simpler handoff using a few relevant images and a focused prompt may be more practical for the generation workflow.

**Impact**

Extra packaging created friction without proving that the video tool could use the additional material.

**Lesson**

More input files do not necessarily produce better video. Each reference should have a clear purpose.

**Prevention rule**

For each clip, prepare:
- One primary visual reference when possible.
- Only additional reference images needed to preserve identity, composition, or continuity.
- One focused prompt describing the action, camera movement, style, and intended ending.
- A separate negative/consistency instruction where the tool supports it.

Do not assume this exact input count is supported by every model. Confirm the selected mode first.

---

### LSN-003 — Generate short clips as separate shots, then assemble them

**Date:** 2026-12-22  
**Project:** New Wolf World — Episode 01  
**Category:** Generation / editing  
**Status:** Adopted workflow

**What happened**

The pilot concept (the since-superseded First Flame pilot) was divided into three distinct visual beats: the dying star, the birth of the sun and planets, and the Galaxy Wolf reveal.

**Lesson**

Separating shots makes it easier to control each visual beat, regenerate a weak section, and review continuity before final assembly.

**Prevention rule**

Generate and review each planned clip separately. Keep clip IDs and filenames consistent. Assemble only selected clips in the approved order, and inspect the complete edit for jumps and timing problems.

---

### LSN-004 — Resolve runtime and narration timing before recording

**Date:** 2026-12-22  
**Project:** New Wolf World — Episode 01  
**Category:** Script / audio  
**Status:** Open issue identified

**What happened**

The storyboard assigned narration to an approximately eight-second video, while another note estimated the full narration at approximately twenty seconds.

**Impact**

The original narration cannot fit naturally into the planned runtime without substantial compression or a longer edit.

**Lesson**

Narration duration, clip duration, and edit timing must agree before recording. A script that reads well on paper may not fit the actual video.

**Prevention rule**

Estimate spoken duration at a natural pace, include pauses, and lock the runtime before recording. If the script does not fit, revise the script or extend the edit. Do not solve the mismatch by making narration unintelligibly fast.

---

### LSN-005 — Lock visual continuity between adjacent clips

**Date:** 2026-12-22  
**Project:** New Wolf World — Episode 01  
**Category:** Visual continuity  
**Status:** Adopted workflow

**What happened**

The second clip establishes a golden sun and three planets. The third clip must begin from the same system before revealing the wolf.

**Lesson**

Text-only instructions such as "the same planets as before" may not be enough to guarantee visual continuity between separately generated clips.

**Prevention rule**

Reuse approved reference frames or matching images wherever the generation mode supports them. Record the identity, count, relative positions, colours, and appearance of important objects in the asset manifest. Review clip joins before approving the edit.

---

### LSN-006 — A generated still image is not proof that the video motion is usable

**Date:** 2026-12-22  
**Project:** DreamwildWorld production  
**Category:** Video QA  
**Status:** Adopted workflow

**Lesson**

A visually attractive frame can still come from a clip with flicker, distorted anatomy, unstable objects, unwanted camera movement, or poor transitions.

**Prevention rule**

Review the full rendered clip in motion. Check the opening, middle, ending, subject consistency, camera movement, artifacts, and whether the intended action actually happens. Approve the video asset, not just its thumbnail.

---

### LSN-007 — Staging that reads well as a still can fail in motion: ground the action

**Date:** 2026-12-23 (recorded 2026-12-26)  
**Story / episode:** New Wolf World — EP01 battle preview, Clip 1  
**Category:** Video generation / Prompt writing  
**Status:** Process rule established

**What happened**

Three 10-second Gemini tests of the opening charge, generated from a floating confrontation frame in an empty void, were reviewed and rejected.

**Impact**

Three generations were spent with no usable footage, and the opening had to be redesigned.

**Root cause**

Recorded rejection reasons: the wolves floated, the action was mirrored, the camera stayed static, and the eyes were wrong. The floating, symmetrical start frame likely invited a held face-off instead of real movement (unconfirmed).

**Prevention rule**

For combat, give the wolves solid ground and describe physical action beat by beat (footfalls, weight shifts, staggered timing, camera cuts). Use a start frame that already shows anticipation and contact with the ground. Check eyes against the approved close-up on every clip.

**Related files / links**

[Clip 1 prompt](stories/new-wolf-world/episode-01/production/CLIP-01-ANIME-ACTION-PROMPT.md) · [grounded keyframe](stories/new-wolf-world/episode-01/assets/clip-01-anime-grounded-keyframe.jpg) · [production status](stories/new-wolf-world/episode-01/production/BATTLE-PRODUCTION-STATUS.md)

---

### LSN-008 — Retire old instructions in the same change that sets a new direction

**Date:** 2026-12-26  
**Story / episode:** New Wolf World — EP01  
**Category:** Repository and file management  
**Status:** Process rule established

**What happened**

New directions (canon origin story, no music, 30-second battle preview, grounded anime staging) were added in new files while older files still read as current: the First Flame pilot's orchestral score and Kling prompts, a 24-second battle design, and the floating staging. An editor could not tell which instructions to follow.

**Impact**

The repository was judged not ready for editing until the documents were reconciled.

**Prevention rule**

Each story keeps a `VIDEO-INDEX.md` naming the one current document per video. When a direction changes, update the index and move every replaced file into an `_superseded/` folder with a banner, in the same commit or pull request. Never leave two "current" instructions for the same video.

**Related files / links**

[New Wolf World video index](stories/new-wolf-world/VIDEO-INDEX.md)

## Reusable mistake / lesson template

Copy this section for every new lesson.

### LSN-XXX — [Short description]

**Date:** YYYY-MM-DD  
**Story / episode:**  
**Category:**  
**Status:** Confirmed / Investigating / Process rule established

**What happened**

[Describe the actual event or mistake.]

**Expected result**

[What should have happened.]

**Actual result**

[What happened instead.]

**Impact**

[Rework, failed generation, wasted credits, continuity issue, delay, or other impact.]

**Root cause**

[Confirmed cause, or "Unknown — investigation needed."]

**Lesson**

[What we learned.]

**Prevention rule**

[Concrete instruction for future work.]

**Related files / links**

[Links to prompt, clip, asset, issue, or episode.]

---

## Categories

Use one or more of these categories when adding an entry:

- Story planning and canon
- Prompt writing
- Tool compatibility
- Image generation
- Video generation
- Character consistency
- Environment continuity
- Asset management
- Audio and narration
- Editing and transitions
- Quality assurance
- Publishing and release
- Repository and file management

## Review routine

At the start of a new story or episode:
1. Read this file.
2. Apply relevant prevention rules during planning.
3. Check whether any previous lesson applies to the selected generation tool or mode.
4. Add new lessons after a failure or useful discovery.
5. Update a lesson if later evidence changes the suspected root cause.

At the end of an episode, review the production notes and add any reusable lesson that would prevent the same mistake in another story.
