# Kling 4.5 — Episode 01 prompts

Use each prompt as a separate generation. Set the project to 9:16 vertical, 1080 × 1920 target. The source boards specify approximately 2.5s, 2.5s, and 3.0s. Use image references for the start/end frames wherever possible.

## Length settings

Kling 4.5 generates whole seconds with a 3-second minimum ([tool limits](../../../../production/TOOLS.md)), so 2.5 s cannot be selected.

| Clip | Generate | Use in edit | Trim |
|---|---:|---:|---|
| 1A | 3 s | 2.5 s | From the start, to keep the explosion |
| 1B | 3 s | 2.5 s | From the start, to keep the last frame that joins 1C |
| 1C | 3 s | 3.0 s | None |

If the wolf reveal feels rushed, generate 1C at 4–5 s and extend the edit.

## Global negative / consistency direction

No text, no captions, no logos, no watermark, no border, no letterboxing. No extra planets, moons, rings, spacecraft, buildings, characters, or UI. Avoid flicker, morphing, melting geometry, unstable planet positions, inconsistent star design, or wolf anatomy changes. Keep camera motion smooth and deliberate. Preserve the input composition and character identity.

## Clip 1A — The Dying Star (2.5 seconds)

**Prompt**

9:16 vertical cinematic deep-space shot, ultra-detailed 4K-film look, high contrast, volumetric nebula, realistic cosmic particles and stardust. A lone cyan-white star in deep space collapses inward, its light compressing into a brilliant pinprick, then erupts into a massive golden and violet shockwave. Volumetric nebula expands outward with realistic particles and smooth motion. Camera: slow, steady forward push toward the star, centered composition. Deep blue/cyan energy transitions into gold and violet. No text, no watermark, no letterboxing.

**Start reference:** Cyan-white dying star, compact and intensely luminous, surrounded by dark blue cosmic space.  
**End reference:** Brilliant central golden-white explosion with a wide violet/gold shockwave and radiating cosmic dust.

**Sound cue:** Deep space hum → tightening implosion → massive cosmic boom with stardust crackle.

## Clip 1B — New Sun & Orbiting Worlds (2.5 seconds)

**Prompt**

9:16 vertical cinematic space shot, warm amber nebula and drifting stardust, ultra-detailed realistic cosmic lighting, 4K cinematic look. The post-explosion dust clears to reveal a newly ignited golden sun. Three worlds emerge and settle into stable elegant orbital paths around it: two rocky planets and one blue ocean world. The worlds move slowly and gracefully, with clear separation and believable scale. Camera: smooth, slow upward tracking through the dust to reveal the system, with subtle parallax and depth. Warm golden sunlight, amber dust, restrained highlights. No text, no watermark, no letterboxing.

**Start reference:** Golden/amber cosmic cloud left by the explosion, light beginning to clear.  
**End reference:** Bright golden sun with three clearly visible orbiting planets: two rocky bodies and one blue ocean planet.

**Sound cue:** Luminous ignition swell → warm celestial drone → subtle orbital whoosh.

## Clip 1C — The Galaxy Wolf Reveal (3.0 seconds)

**Prompt**

9:16 vertical epic cosmic-scale reveal, highly detailed cinematic composition. Begin with the newly formed golden sun and the same three orbiting planets visible in the lower portion of the frame. The camera slowly pulls back and tilts upward to reveal a colossal Galaxy Wolf towering above the star system. The wolf has dark charcoal-black fur, luminous golden/amber eyes, and subtle glowing constellation lines and star-like markings across its fur. Flowing galaxies, nebulae, and delicate spiral-galaxy forms are visible around and behind the wolf. The wolf remains majestic and still while the camera reveals its enormous scale. Maintain the exact same solar-system design and planet identities from the preceding clip. Smooth cinematic camera movement, volumetric lighting, deep cosmic background. No text, no watermark, no letterboxing.

**Start reference:** The established sun and the same three planets in orbit.  
**End reference:** Full majestic reveal of the Galaxy Wolf looming above the small solar system, golden eyes and constellation markings visible.

**Sound cue:** Vast low cosmic rumble → single ethereal chime → lingering resonant space reverb.

## Generation notes

- Generate 1A, 1B, and 1C separately.
- Prefer image-to-video with the supplied start/end reference frames over text-only generation when possible.
- If Kling cannot accept paired start and end frames in the chosen mode, use the start image as the reference and describe the intended end-state explicitly in the prompt.
- Keep each clip close to its assigned duration. If the tool outputs longer clips, trim during editing.
- Review all three outputs for character/planet consistency before assembly.
