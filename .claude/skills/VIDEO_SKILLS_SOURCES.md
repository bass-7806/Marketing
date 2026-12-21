# Video-editing skills: sources

Installed 2026-12-20 from these upstream repos. All are MIT-licensed. Each skill is pinned to the commit listed below.

| Skill folder(s) | Upstream repo | Commit |
|---|---|---|
| ghost-editor | https://github.com/kurbaitaev/ghost-editor | 3f0fd7d |
| shorts | https://github.com/AgriciDaniel/claude-shorts | a369fad |
| gsap-* (8) | https://github.com/greensock/gsap-skills | aed9cfd |
| threejs-* (13) | https://github.com/CloudAI-X/threejs-skills | 0e18186 |
| ffmpeg-skill | https://github.com/kajisho5/ffmpeg-skill | 69925be |
| motion-skills hub (10): explainer-video, repo-launch-video, chart-animation, animated-infographic, remotion-video, javascript-animation, animation-principles, motion-art-direction, talking-head-b-roll, lower-thirds | https://github.com/iart-ai/motion-skills | eaa7341 |

Notes:
- ghost-editor: docs/media (README demo GIFs, about 16 MB) was left out. Optional features need GEMINI_API_KEY, ELEVENLABS_API_KEY or APIFY_TOKEN set as environment variables. Never commit a .env file.
- ghost-editor/skills/zernio posts to social media through Zernio. Bwell schedules posts through Metricool, so Zernio is not set up.
- shorts: dependencies are installed with its setup.sh; that step was not run here.
- ffmpeg-skill: only the agent skill itself was vendored (SKILL.md, scripts, references, templates, assets). Demos, site, tests and the repo's own maintenance skills were left out. Runs locally with FFmpeg; no cloud calls.
- motion-skills: the hub ships 10 of the 56 skills; the rest live in iart-ai pack repos. talking-head-b-roll can optionally use ELEVENLABS_API_KEY for transcription (local whisper otherwise).

## Not installed (decided 2026-12-21)

| Item | Repo | Reason |
|---|---|---|
| ReelMimic | edenfunf/reelmimic | Full web app (43 MB) that runs agents with full-access sandbox and can auto-post; install on a local machine if needed, not in this repo |
| Motion Design Skill | iart-ai/motion-design-skills (likely) | Its main skills (remotion-video, motion-art-direction) already come with motion-skills |
| MotionClone | LPengYang/MotionClone | Research code needing a GPU, not an agent skill |
| Awesome Video Skills | zhuyansen/awesome-claude-video-skills | Link list only, nothing to install |
