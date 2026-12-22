# Video tool limits

**Last checked:** 2026-12-22. These change often. Check the tool's own settings panel before planning clip lengths or preparing assets (see LSN-001 and LSN-007 in [lessons.md](../lessons.md)).

## Quick comparison

| | Kling 4.5 Preview | Google Flow: Omni Flash 1.2 | Google Flow: Veo 3.1 Lite |
|---|---|---|---|
| Clip length | 3–45 s, whole seconds | 3–10 s free; 3–15 s on Plus, Pro or Ultra | 4, 6 or 8 s |
| 9:16 vertical | Yes | Yes | Yes |
| Start image | Yes | Yes (web only) | Yes |
| Start + end image | Yes | Not confirmed; check in Flow | Yes |
| Reference images | Varies by platform | Yes ("Ingredients") | Yes, 8 s clips only |
| Extend a clip | Not checked | Paid plans, web only | No |
| Resolution | 480p draft or 1080p | 360p draft or 720p; paid plans can upscale 360p clips | 720p |
| Sound | Generated with the video | Check in Flow | Check in Flow |

## What this means for planning

- **Nothing here generates a clip under 3 seconds.** Shorter beats are fine in the edit: generate at the minimum, then trim.
- **Kling uses whole seconds.** Plan 3 s or 4 s, not 3.5 s.
- **Draft first.** Use the low-resolution setting to test motion. Re-running a prompt at high resolution can give a different take, so use the tool's upgrade or upscale option on the approved draft where there is one.
- **No separate negative-prompt box was found for Kling 4.5** in the guide consulted. Put exclusions inside the prompt.
- **The Kling facts come from third-party platforms.** Kling's own app may differ, especially on reference images.

## Before generating

- [ ] Model and mode selected, and its limits match the shot list
- [ ] 9:16 set in the tool's settings, not only in the prompt
- [ ] Credit cost checked
- [ ] Reference images are final and correctly named
- [ ] Prompt saved in the episode's `prompts/` folder

## Sources

- [Google Flow Help: models and supported features](https://support.google.com/flow/answer/16352836?hl=en)
- [Kling 4.5 Preview tutorial](https://computingforgeeks.com/how-to-access-kling-4-5-preview/)
- [Higgsfield: Kling 4.5](https://higgsfield.ai/blog/kling-4-5-on-higgsfield)
