# Build an AI Tennis Coach

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-an-ai-tennis-coach](https://github.com/SFitz911/nextwork-build-an-ai-tennis-coach) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an AI Tennis Coach](https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Measure tennis strokes from phone video and create an AI coaching report.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs my personal data; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Measure tennis strokes from phone video and create an AI coaching report. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A set of numbered pose videos produced locally with MediaPipe plus OpenCV. You can play each clip to inspect full-body tracking through every stroke.
- Per-stroke CSV measurements where you can inspect wrist speed, body turn, knee bend, plus inferred contact position.
- A before-and-after coaching report from Claude Code with professional-reference differences, one priority cue, plus an immediate retest verdict.
- Secret Mission: Adapt the same pipeline to coach 10 repetitions of a golf swing, running stride, or basketball shot.

## Skills & tools

Pose estimation, Video analysis, Coaching reports

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Local Pose Lab
2. Film the Baseline and Reveal the Skeleton
3. Turn Repeated Strokes into Numbers
4. Compare with a Pro and Choose One Cue
5. Practise, Refilm, and Measure the Change

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-an-ai-tennis-coach/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Local Pose Lab

- [ ] Prepare uv version 0.13.7 for the project.
- [ ] Scaffold the local workspace with Claude Code.
- [ ] Build the environment for local pose processing.
- [ ] Check your installed uv version by running this command:
- [ ] Install uv version 0.13.7 by running this command:
- [ ] Close the current Terminal window after the installer finishes.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Terminal into Spotlight.

### Step 2: Film the Baseline and Reveal the Skeleton

- [ ] Set up a stable side-on camera view that keeps your complete body visible.
- [ ] Record separate baseline clips for your forehand and backhand.
- [ ] Generate a five-second skeleton overlay to check landmark tracking.
- [ ] Use a phone that you own or have permission to borrow.
- [ ] Choose a court or safe open practice space with room for complete strokes.
- [ ] Secure the phone on a tripod or fence clamp.
- [ ] Use a stable courtside surface if neither support is available.
- [ ] Position the camera side-on to your hitting direction.

### Step 3: Turn Repeated Strokes into Numbers

- [ ] Create the repeated-movement analyzer plus its coaching instructions.
- [ ] Analyze the forehand baseline plus the backhand baseline.
- [ ] Check stroke alignment plus the exported measurements.
- [ ] Switch back to the Claude Code session in ai-tennis-coach.
- [ ] Ask Claude Code to create coach.py from the complete project code.
- [ ] Ask Claude Code to create coaching_prompt.md from the complete project code.
- [ ] Inspect the project file list in Claude Code.
- [ ] The capture functions turn every reliable video frame into normalized plus world-coordinate pose records.

### Step 4: Compare with a Pro and Choose One Cue

- [ ] Add authorized professional forehand and backhand reference clips.
- [ ] Analyze both references with settings that match the baseline recordings.
- [ ] Generate a coaching report with one body-based priority cue.
- [ ] Press Cmd+Space to open macOS search.
- [ ] Type Finder and press Enter.
- [ ] Locate an authorized side-on professional forehand clip with the full body visible.
- [ ] Copy the forehand clip into the ai-tennis-coach/videos folder.
- [ ] Rename the forehand clip to videos/pro_forehand.mp4.

### Step 5: Practise, Refilm, and Measure the Change

- [ ] Practise only the selected cue for five focused minutes.
- [ ] Capture five retest repetitions from the unchanged camera position.
- [ ] Turn the retest measurements into a before-and-after verdict.
- [ ] Return to the priority cue in outputs/coaching_report.md.
- [ ] Identify the target proxy connected to that cue.
- [ ] Keep the camera support in its baseline position.
- [ ] Practise only the selected cue for five focused minutes.
- [ ] Stop immediately if the movement causes pain.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It works on my own personal data and accounts, which I keep out of a public learning portfolio. It analyzes phone video of my own tennis strokes.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
