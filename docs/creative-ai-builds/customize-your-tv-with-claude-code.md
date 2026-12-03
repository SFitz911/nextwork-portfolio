# Customize Your TV with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-customize-your-tv-with-claude-code](https://github.com/SFitz911/nextwork-customize-your-tv-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/d1f93300-eaec-401a-876c-d627e974a28b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Customize Your TV with Claude Code](https://nextwork.ai/projects/d1f93300-eaec-401a-876c-d627e974a28b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude Code to safely replace your Android TV launcher and prove recovery.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Use Claude Code to safely replace your Android TV launcher and prove recovery. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- Press Home to see the minimal theme with your most-used apps arranged first.
- Restore the stock Home on demand. Reapply the approved cleanup after proving recovery works.
- Capture before, restored, and final screenshots. Open Settings with the physical remote. Display an HDMI input. Launch three favorite apps. Verify the network ADB port is closed.
- Secret Mission: measure a three-task remote baseline. Rearrange the Home tiles without ADB. Beat the original route with a lower count or time.

## Skills & tools

ADB, Android TV, Recovery planning

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Prepare Your Mac and Safety Rails
2. Connect and Probe the TV
3. Back Up and Apply Approved Cleanup
4. Install and Personalize Clean Home
5. Prove Recovery and Lock ADB

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-customize-your-tv-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/d1f93300-eaec-401a-876c-d627e974a28b>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Prepare Your Mac and Safety Rails

- [ ] Check the Mac toolchain and record every installed version.
- [ ] Install the required development tools through a supported Homebrew setup.
- [ ] Prepare CleanYourTV and start Claude Code with Manual permissions.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Terminal into the search field.
- [ ] Press Return to open macOS Terminal.
- [ ] Check your macOS version by running this command:
- [ ] Check your existing Claude Code installation by running this command:

### Step 2: Connect and Probe the TV

- [ ] Enable only the debugging route that your TV provides.
- [ ] Authorize a read-only connection from your Mac.
- [ ] Probe compatibility and capture the stock Home.
- [ ] Open Settings on the TV using its physical remote.
- [ ] Select Device Preferences.
- [ ] Select About.
- [ ] Highlight Build.
- [ ] Press OK seven times.

### Step 3: Back Up and Apply Approved Cleanup

- [ ] Create a dated package-state backup with a recovery plan.
- [ ] Review every cleanup candidate before adding it to the approved list.
- [ ] Disable the approved packages in small batches before testing the TV.
- [ ] Switch back to the Claude Code session from earlier.
- [ ] Ask Claude to follow the Back up first section of PROMPT.md.
- [ ] Ask Claude to create a dated recovery folder under backups/<dated-run>/.
- [ ] Ask Claude to save the full package list in the dated recovery folder.
- [ ] Ask Claude to save the existing disabled-package list in the dated recovery folder.

### Step 4: Install and Personalize Clean Home

- [ ] Install CleanYourTV 3.3 through the guarded launcher handover.
- [ ] Apply the built-in minimal theme before arranging your favorite apps.
- [ ] Verify essential controls before capturing the personalized Home.
- [ ] Switch back to the Claude Code session from earlier.
- [ ] Ask Claude to rerun the repository compatibility checks.
- [ ] Use your recorded TV address in place of <TV-IP> in the command below.
- [ ] Ask Claude to build and install the launcher by running this command:
- [ ] The TV_HOST value limits this installation to your recorded TV.

### Step 5: Prove Recovery and Lock ADB

- [ ] Prove that the saved recovery record returns the original launcher and package state.
- [ ] Reapply the approved cleanup with the personalized minimal Home.
- [ ] Prove that every recorded network debugging port refuses connections.
- [ ] Return to the ordinary Terminal window in the existing cleanyourtv directory.
- [ ] Replace <TV-IP> in the command below with the recorded TV address.
- [ ] Replace <approved-list> with approved-debloat.txt.
- [ ] Restore the original package and Home state by running this command:
- [ ] The TV_HOST value directs the repository workflow to your authorized TV.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs an Android TV reachable over ADB.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/d1f93300-eaec-401a-876c-d627e974a28b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
