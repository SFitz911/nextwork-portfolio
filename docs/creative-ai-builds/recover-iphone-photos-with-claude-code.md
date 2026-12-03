# Recover iPhone Photos with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-recover-iphone-photos-with-claude-code](https://github.com/SFitz911/nextwork-recover-iphone-photos-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/970ea045-830e-4311-8f7b-af23ff830fd9) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Recover iPhone Photos with Claude Code](https://nextwork.ai/projects/970ea045-830e-4311-8f7b-af23ff830fd9) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a safe local tool to recover, audit, and browse iPhone backup media.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; my personal data; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a safe local tool to recover, audit, and browse iPhone backup media. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- Used a copied index from Manifest.db to reveal camera-roll paths while the original backup stays unchanged.
- Recovered available photos and videos into year folders with date-based filenames.
- Reviewed every recovery outcome through a CSV audit report plus a local gallery for supported images and videos.
- Secret Mission: Create a second gallery that shows only one selected year without copying the media again.

## Skills & tools

iOS backups, Data recovery, Privacy

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Recovery Toolkit
2. Find Your iPhone Backup
3. Preview the Camera Roll Index
4. Recover and Audit Your Media
5. Browse the Recovery Gallery

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-recover-iphone-photos-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/970ea045-830e-4311-8f7b-af23ff830fd9>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Recovery Toolkit

- [ ] Verify your existing Claude Code access plus a supported browser.
- [ ] Install the pinned Python and ExifTool versions.
- [ ] Install the pinned backup reader plus verify the complete toolkit.
- [ ] Verify Claude Code by running this command:
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Safari into the search field.
- [ ] Press Enter to open Safari.
- [ ] Press the Windows key to open Windows search.

### Step 2: Find Your iPhone Backup

- [ ] Locate the documented backup folder on your computer.
- [ ] Select one authorized backup candidate without changing it.
- [ ] Confirm that the candidate has the files required for recovery.
- [ ] Press Cmd+Space to open Spotlight search.
- [ ] Type Finder and press Enter to open Finder.
- [ ] Click Go in the menu bar.
- [ ] Select Go to Folder.
- [ ] Enter ~/Library/Application Support/MobileSync/Backup/.

### Step 3: Preview the Camera Roll Index

- [ ] Create the iphone-recovery project with Claude Code.
- [ ] Install the pinned project requirement from requirements.txt.
- [ ] Preview camera-roll paths through a copied Manifest.db index.
- [ ] Use your computer's file manager to create an empty folder named iphone-recovery on your Desktop.
- [ ] Use the file manager's folder context menu to open a terminal inside iphone-recovery.
- [ ] Start Claude Code in the current folder by running this command:
- [ ] Ask Claude Code to create requirements.txt and recover.py from the project's Complete Code.
- [ ] Tell Claude Code to preserve the exact dependency version and every safety check from the Complete Code.

### Step 4: Recover and Audit Your Media

- [ ] Confirm the recovery script preserves its read-only boundaries.
- [ ] Recover supported camera-roll files into dated year folders.
- [ ] Audit the recovery report against several recovered files.
- [ ] Switch back to the Claude Code session from earlier.
- [ ] Ask Claude Code to review recover.py without editing it.
- [ ] Ask it to confirm that only recovery-output/working_index/Manifest.db is queried.
- [ ] Ask it to confirm that source media is only read.
- [ ] Ask it to confirm that every write stays below recovery-output.

### Step 5: Browse the Recovery Gallery

- [ ] Start a local-only server for the recovery gallery.
- [ ] Inspect recovered media in your browser.
- [ ] Verify the gallery summary against the CSV audit report.
- [ ] Switch back to the terminal in your iphone-recovery folder from earlier.
- [ ] Start the local gallery server by running this command:
- [ ] The --bind 127.0.0.1 option limits the server to your computer.
- [ ] The --directory recovery-output option serves the generated gallery and recovered media.
- [ ] The 8000 value selects the local port used by the gallery address.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It works on my own personal data and accounts, which I keep out of a public learning portfolio. It needs a real iPhone backup.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/970ea045-830e-4311-8f7b-af23ff830fd9> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
