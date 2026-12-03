# Build a Mac Toolkit with Vorssaint

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-mac-toolkit-with-vorssaint](https://github.com/SFitz911/nextwork-build-a-mac-toolkit-with-vorssaint) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/6a8c2f60-2158-4837-8714-3baff66bb3bc) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Mac Toolkit with Vorssaint](https://nextwork.ai/projects/6a8c2f60-2158-4837-8714-3baff66bb3bc) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Configure Vorssaint tools and audit macOS permissions with least privilege.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs a Mac (macOS-only tooling), which I can't use or create from this setup.

## Overview

Configure Vorssaint tools and audit macOS permissions with least privilege. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A live menu bar view that shows CPU and Memory beside the Vorssaint icon. Keep awake counts down a deliberate 30-minute session.
- A daily control panel whose global shortcuts arrange the active window. Clipboard history recalls three copied lines. Volume mixer changes browser audio after its on-demand grant.
- A three-part capture workflow that gives you a screenshot, pasted screen text, and a short recording with microphone audio.
- Secret Mission: Connect an existing Claude Code or Codex installation to Vorssaint's AI Agents view, then see its usage or limits appear after one reply.

## Skills & tools

macOS, Least privilege, Permissions auditing

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Install and Tailor Vorssaint
2. Enable Live Status and Test the Mixer
3. Grant Audio Access and Arrange Windows
4. Capture Screens, Text, and a Recording
5. Audit Access and Check for Updates

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-mac-toolkit-with-vorssaint/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/6a8c2f60-2158-4837-8714-3baff66bb3bc>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Install and Tailor Vorssaint

- [ ] Install Vorssaint 3.4.4 with Homebrew or the official disk image.
- [ ] Finish with nine installed features: Volume mixer, Keep awake, CPU, Memory, Window layout, Clipboard, Screenshot, Copy text from screen, and Screen recording.
- [ ] Complete onboarding with Accessibility and Screen Recording permissions granted.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Terminal.
- [ ] Press Enter to open Terminal.
- [ ] Install Vorssaint through the Homebrew cask by running this command:
- [ ] The brew install part asks Homebrew to install software.

### Step 2: Enable Live Status and Test the Mixer

- [ ] Display live CPU and Memory readings beside the Vorssaint icon.
- [ ] Run Keep awake for a fixed 30-minute session with the remaining time visible.
- [ ] Move the active browser window between the left and right layouts with the built-in shortcuts.
- [ ] Enable CPU in the menu bar Monitor controls.
- [ ] Click the Vorssaint icon in the menu bar.
- [ ] Select Settings.
- [ ] Find the Monitor controls for the menu bar.
- [ ] Turn on CPU.

### Step 3: Grant Audio Access and Arrange Windows

- [ ] Play browser audio and see Volume mixer ask for System Audio Recording.
- [ ] Grant System Audio Recording to Vorssaint while Microphone stays ungranted.
- [ ] Confirm the browser's mixer slider changes only that browser's audio.
- [ ] Start audio playback in your current browser.
- [ ] Switch to your open browser window.
- [ ] Use the page's playback control to start its audio.
- [ ] Test the browser entry by dragging its Volume mixer slider while the audio plays.
- [ ] Click the Vorssaint icon in the menu bar.

### Step 4: Capture Screens, Text, and a Recording

- [ ] Capture a small area of the project page in the capture preview.
- [ ] Turn a short paragraph from the project page into editable pasted text.
- [ ] Create a short screen recording with your microphone voice and hear it during playback.
- [ ] Use Screenshot in Vorssaint's menu panel to capture a small area of the project page.
- [ ] Click the Vorssaint icon in the menu bar.
- [ ] Select the Screenshot tile.
- [ ] Drag across a small area of the project page.
- [ ] Release your pointer to finish the capture.

### Step 5: Audit Access and Check for Updates

- [ ] Fill Clipboard history with three post-install entries.
- [ ] Open Clipboard history with Control-Option-Command-K.
- [ ] Run the in-app update check in Vorssaint. Confirm the current release or complete the offered update.
- [ ] Copy CPU ready from this project page.
- [ ] Copy Mixer ready from this project page.
- [ ] Copy Capture ready from this project page.
- [ ] Press Control-Option-Command-K to open Clipboard history.
- [ ] Copy each missing line again as a separate selection.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). Vorssaint and the macOS permission audit only run on macOS.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/6a8c2f60-2158-4837-8714-3baff66bb3bc> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
