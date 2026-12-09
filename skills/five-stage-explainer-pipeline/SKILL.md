---
name: five-stage-explainer-pipeline
description: Guides a 5-stage video production workflow for talking head, green screen, short and long-form explainer videos with free local tool auto-setup, color code and visual options, script and shoot cleanup, storyboard approval checkpoints, highlighted link screenshots, subtle textures, transitions, SFX, and local rendering. Use when creating or running a 5-stage explainer video workflow, setting up a GitHub skills repo, or managing storyboard approvals and media options.
---

# Five-Stage Explainer Pipeline

## Summary
Breaks explainer video production into 5 separated stages with explicit checkpoints so raw talking-head or green-screen footage and scripts become approved storyboards and locally rendered videos using free tools.

## When to Use
- When running a 5-stage workflow for talking head or green screen videos (Short or long-form)
- When collecting color codes, topic mood, B-roll mode, screenshot highlight rules, texture options, and clean-layout settings before editing
- When cleaning raw scripts and footage, reviewing storyboards, and approving each stage before rendering
- When verifying or installing free local tools (`FFmpeg`, `Python` with `Pillow`, `Playwright` or `yt-dlp`) while skipping already-installed tools

## Steps
1. **Stage 1 - Setup and Free Tools Check:** Inspect the system for required free tools (`FFmpeg`, `Python` with `Pillow`, `Playwright` or `yt-dlp`). Skip any tool that is already installed and install only missing free tools. Confirm aspect ratio (`9:16` Short or `16:9` long-form) and clean-layout preferences (clear outer margins, no unwanted text or watermarks, and no background blur where manual post-production layering is needed).
2. **Stage 2 - Colors, Mood and Visual Options:** Ask the user for brand and accent hex color codes, topic mood, B-roll preference (AI-generated visuals, copyright-free stock media, or a mix), citation style for real data, screenshot highlight rules (highlighting the exact link, statistic, or section discussed in the script), and subtle texture choices (film grain, paper grain, grid overlay, or none).
3. **Stage 3 - Script and Shoot Cleanup:** Remove retakes, stumbles, dead air, and unnecessary lines from the script and raw talking-head or green-screen footage while preserving the core message.
4. **Stage 4 - Storyboard and Step-by-Step Approval:** Present a scene-by-scene storyboard detailing shot type, B-roll or green-screen placement, motion graphics, highlighted link screenshots, textures, transitions, SFX cues, and source citations. Pause at each step for user options and explicit approval.
5. **Stage 5 - Color Grade, Assets and Final Render:** After approval, apply topic-mood color grading, chroma key cleanup, subtle textures, highlighted link screenshots, transitions, and SFX, then render the final video locally using free tools.

## Gotchas
- Never render a final video or skip approval checkpoints before the user approves the storyboard and options.
- Never use copyrighted footage without a clear free or open license, and never invent statistics or data sources.
- Never install paid software when a free local or open-source alternative works.
- Keep screenshot highlights and textures subtle so text stays legible and matches the chosen color codes.
