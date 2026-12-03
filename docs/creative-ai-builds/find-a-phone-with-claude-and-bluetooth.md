# Find a Phone with Claude and Bluetooth

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-find-a-phone-with-claude-and-bluetooth](https://github.com/SFitz911/nextwork-find-a-phone-with-claude-and-bluetooth) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/ab537dfe-bcde-4c54-8796-b29f0e7ae967) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Find a Phone with Claude and Bluetooth](https://nextwork.ai/projects/ab537dfe-bcde-4c54-8796-b29f0e7ae967) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a Swift tool to find an owned Bluetooth device using RSSI.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs a Mac (macOS-only tooling); physical hardware; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a Swift tool to find an owned Bluetooth device using RSSI. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A live signal survey in Terminal that shows changing RSSI readings for nearby Bluetooth devices.
- A focused hunt mode with a smoothed RSSI display for one owned device. Proximity clicks speed up as you move closer.
- A privacy-safe hunt recording that hides unrelated names and identifiers. Your notes preserve the elapsed time and strongest reading.
- Secret Mission: Measure three locations or obstacles to create a personal signal map for your home.

## Skills & tools

Swift, CoreBluetooth, RSSI

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Mac and Claude Code
2. Make Nearby Bluetooth Signals Visible
3. Turn the Scanner into Hunt Mode
4. Add Parking-Sensor Sound
5. Redact, Record, and Find the Hidden Device

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-find-a-phone-with-claude-and-bluetooth/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/ab537dfe-bcde-4c54-8796-b29f0e7ae967>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Mac and Claude Code

- [ ] Confirm that the Mac is ready for Bluetooth scanning.
- [ ] Install the Apple development tools with Swift 5.9 or later.
- [ ] Install Claude Code inside an empty findphone folder.
- [ ] Press Command-Space to open Spotlight.
- [ ] Type Terminal into the search field.
- [ ] Press Return to open Terminal.
- [ ] Check the installed macOS version by running this command:
- [ ] Find the ProductVersion line in the output.

### Step 2: Make Nearby Bluetooth Signals Visible

- [ ] Build the first survey scanner with Claude Code.
- [ ] Run the scanner with Bluetooth access enabled.
- [ ] Move an owned device to expose noisy RSSI readings.
- [ ] Review each requested file if Claude Code asks for edit permission.
- [ ] Send this build request to Claude Code:
- [ ] The Package.swift manifest defines a macOS executable named findphone.
- [ ] The Finder.swift file owns Bluetooth scanning plus the live survey.
- [ ] Duplicate discoveries let the same peripheral report new signal readings.

### Step 3: Turn the Scanner into Hunt Mode

- [ ] Add a hunt mode that follows one confirmed owned device.
- [ ] Find the exact name of your owned target without sharing the unredacted list.
- [ ] Test the smoothed signal while moving toward the target.
- [ ] Switch back to the Claude Code session running in your findphone folder.
- [ ] Ask Claude Code to add hunt mode by pasting this prompt:
- [ ] The exact target name keeps hunt mode focused on the owned device you choose.
- [ ] The --owned requirement makes you confirm ownership before the app connects.
- [ ] The newest seven readings produce the displayed median instead of exposing every jump.

### Step 4: Add Parking-Sensor Sound

- [ ] Add an AudioToolbox clicker to owned-device hunt mode.
- [ ] Map smoothed signal strength to faster or slower clicks.
- [ ] Confirm stale readings stop the sound after ten seconds.
- [ ] Ask Claude Code from earlier to add the sound system by pasting this request:
- [ ] The new Sound.swift file keeps audio playback separate from Bluetooth scanning.
- [ ] The Clicker class loads /System/Library/Sounds/Tink.aiff through AudioToolbox.
- [ ] One-shot timers keep click scheduling independent from the screen refresh.
- [ ] A reading of -95 dBm produces one click per second.

### Step 5: Redact, Record, and Find the Hidden Device

- [ ] Add a redaction mode that hides unrelated device information.
- [ ] Complete a timed hunt for an owned device.
- [ ] Create privacy-safe evidence of the successful hunt.
- [ ] Switch back to Claude Code in the findphone folder.
- [ ] Request the final privacy controls by pasting this prompt:
- [ ] The new --redact flag controls whether identifying Bluetooth details can reach Terminal.
- [ ] Survey mode replaces every device name with Nearby device.
- [ ] List mode replaces every paired-device name with Paired device.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs a Mac with Bluetooth (CoreBluetooth/Swift) and a Bluetooth device I own.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/ab537dfe-bcde-4c54-8796-b29f0e7ae967> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
