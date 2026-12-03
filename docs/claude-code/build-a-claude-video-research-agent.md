# Build a Claude Video Research Agent

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-claude-video-research-agent](https://github.com/SFitz911/nextwork-build-a-claude-video-research-agent) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/bbf42282-43a2-4bf9-a10c-44d9fc6c48ad) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Claude Video Research Agent](https://nextwork.ai/projects/bbf42282-43a2-4bf9-a10c-44d9fc6c48ad) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude Code to turn public videos into local transcripts and insights.*

**Category:** Learning › Claude Code  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Use Claude Code to turn public videos into local transcripts and insights. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A four-platform availability view that records one YouTube, Instagram, TikTok, and Facebook source as available or unavailable without one failed source stopping the batch.
- A local evidence trail for every available video with a working clip, source metadata, screenshot, audio file, and English transcript.
- A content intelligence report with one consistent card per source, cross-platform findings, and exactly three video ideas grounded in the collected evidence.
- Secret Mission: Package the workflow as a reusable Claude Code skill, test it on authorized videos from a different creator, and display one combined creator analysis summary.

## Skills & tools

Claude Code, yt-dlp, Whisper transcripts, Research synthesis

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Choose Your Research Sources
2. Install the Research Toolchain
3. Scan Links and Download Clips
4. Create Screenshots and Transcripts
5. Build Evidence-Backed Content Cards

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-claude-video-research-agent/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/bbf42282-43a2-4bf9-a10c-44d9fc6c48ad>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Choose Your Research Sources

- [ ] Choose one creator or brand you have permission to analyse.
- [ ] Save exactly three direct video links from that creator.
- [ ] Confirm that every link opens an individual video from the same creator.
- [ ] Confirm that you have permission to save and analyse the creator's videos.
- [ ] Save the creator or brand as NextWork or your chosen creator or brand.
- [ ] Select exactly three videos from the chosen creator.
- [ ] Save the first video's direct URL as paste the first direct video URL.
- [ ] Save the second video's direct URL as paste the second direct video URL.

### Step 2: Install the Research Toolchain

- [ ] Check or install the local video and transcription tools.
- [ ] Check or install Claude Code with the billing method you intend to use.
- [ ] Create and verify the research workspace for your three videos.
- [ ] Check all four local tools by running the commands for your operating system:
- [ ] Upgrade Deno by running this command:
- [ ] Confirm that Deno now reports version 2.0 or later by running:
- [ ] Install Homebrew when needed, then install the four tools by running this setup block:
- [ ] Install yt-dlp, Deno, FFmpeg, Git, and CMake before building whisper.cpp by running this setup block:

### Step 3: Scan Links and Download Clips

- [ ] Load the research subject and one public video link for each of the four platforms saved in Step 1 into links.md.
- [ ] Scan every labeled source row into a visible availability table.
- [ ] Download a working clip and metadata for every available source.
- [ ] Restart Claude Code from the video-research-agent folder by running this command:
- [ ] Review the saved research subject and links rendered in the prompt below.
- [ ] Populate links.md by submitting the prefilled prompt to Claude Code:
- [ ] Confirm that Claude Code uses the rendered Step 1 values without asking for the subject or links again.
- [ ] Confirm that YouTube, Instagram, TikTok, and Facebook each have exactly one direct video link.

### Step 4: Create Screenshots and Transcripts

- [ ] Extract storyboard frames at your chosen interval.
- [ ] Create a timed transcript for every available clip.
- [ ] Verify that each available source has both evidence types.
- [ ] Choose the number of seconds between frames: 5.
- [ ] In your Terminal, create the storyboard frames for every downloaded clip at that interval by running these commands:
- [ ] The FRAME_INTERVAL_SECONDS value stores the chosen gap between storyboard images.
- [ ] The fps=1/${FRAME_INTERVAL_SECONDS} filter converts that gap into FFmpeg's output frame rate.
- [ ] Use 2 for more detail when scenes change quickly.

### Step 5: Build Evidence-Backed Content Cards

- [ ] Generate one evidence-backed content card per video.
- [ ] Create a creator-specific editing style guide.
- [ ] Create a creator-specific speaking style guide.
- [ ] Generate one card for every complete evidence pair by submitting this prompt in Claude Code:
- [ ] The shared schema keeps every source consistent.
- [ ] The evidence fields make each observation traceable to a timestamp or storyboard frame.
- [ ] The interpretation boundary stops uncertain details from becoming facts.
- [ ] Create the editing guide by submitting this prompt in Claude Code:

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/bbf42282-43a2-4bf9-a10c-44d9fc6c48ad> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
