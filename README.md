# Antigravity 5-Stage Explainer Video Skills

A no-code, modular skill repository for **Google Antigravity** designed for talking-head and green-screen explainer videos (both **9:16** Shorts/Reels and **16:9** long-form videos). It splits production into five clear stages with human approval checkpoints and free local tools.

## Included Skill

- **`skills/five-stage-explainer-pipeline/SKILL.md`**: Main 5-stage workflow instructions and approval rules.
- **`skills/five-stage-explainer-pipeline/references/stages-and-free-tools.md`**: Free tool list, optional visual settings, and repo layout notes.

## The 5 Stages

1. **Setup & Free Tools Check**: Checks required free local tools (`FFmpeg`, `Python` with `Pillow`, `Playwright` or `yt-dlp`), skips already-installed tools, installs only missing free tools, and confirms aspect ratio (`9:16` or `16:9`) plus clean margin / no-text / no-watermark / no-blur options.
2. **Colors, Mood & Visual Options**: Collects hex color codes, topic mood, B-roll mode (AI visuals, copyright-free stock media, or mix), data source citation format, screenshot highlight rules, and subtle textures (film grain, paper grain, grid, or none).
3. **Script & Shoot Cleanup**: Removes retakes, stumbles, dead air, and unnecessary lines from raw talking-head or green-screen footage and scripts.
4. **Storyboard & Step-by-Step Approval**: Presents a scene-by-scene storyboard (shots, B-roll/green-screen, motion graphics, highlighted link screenshots, textures, transitions, SFX, and data sources) with approval pauses before rendering.
5. **Color Grade, Assets & Final Render**: Applies topic-mood color grading, chroma key cleanup, subtle textures, highlighted link screenshots, transitions, and SFX, then renders locally with free tools.

## Install in Antigravity

```bash
agy plugin install https://github.com/akkuentab-ops/antigravity-5stage-video-skills.git
```

## Example Prompt

> Use the 5-stage explainer video pipeline to plan a video from my script and talking-head footage. Start with Stage 1 free tool checks and ask my Stage 2 color and visual options before editing.
