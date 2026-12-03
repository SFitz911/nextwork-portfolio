# Build a Robot That Feels a Lock

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-robot-that-feels-a-lock](https://github.com/SFitz911/nextwork-build-a-robot-that-feels-a-lock) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/96d96b53-ced0-4139-a432-a6749da2f716) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Robot That Feels a Lock](https://nextwork.ai/projects/96d96b53-ced0-4139-a432-a6749da2f716) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a force-sensing ESP32 robot with supervised Claude control.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; a signed-in Claude.ai / Claude Desktop account, which I can't use or create from this setup.

## Overview

Build a force-sensing ESP32 robot with supervised Claude control. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A calibrated touch rig where the terminal settles near 100 g under the 100 g calibration weight.
- A live force display that responds to pressure while monitor-only mode keeps the servo parked.
- A supervised closed loop where Claude chooses PUSH, HOLD, or BACKOFF while local safety logic controls the final movement.
- Secret Mission: Hide the clear lock from view and identify first contact from the force signature alone.

## Skills & tools

ESP32, Force sensing, Supervised AI control

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Mac and Development Tools
2. Build and Calibrate the Touch Rig
3. Stream Force Data to the Mac
4. Run Claude’s Supervised Control Loop
5. Capture a One-Pin Evidence Run

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-robot-that-feels-a-lock/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/96d96b53-ced0-4139-a432-a6749da2f716>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Mac and Development Tools

- [ ] Confirm your Mac meets the requirement.
- [ ] Inventory every component before assembly.
- [ ] Prepare the Arduino tools plus the local Python workspace.
- [ ] Click the Apple menu in the upper-left corner.
- [ ] Select About This Mac.
- [ ] Confirm the displayed macOS version is 13 or newer.
- [ ] Place the Seeed Studio XIAO ESP32-C3 on your workspace.
- [ ] Place the Adafruit HX711 board beside it.

### Step 2: Build and Calibrate the Touch Rig

- [ ] Mount the load cell with the servo and blunt probe on its free end.
- [ ] Wire the force sensor plus a separately powered servo to the XIAO ESP32-C3.
- [ ] Upload the safety firmware and calibrate the sensor with a 100 g weight.
- [ ] Keep the switched 3xAA battery holder turned off.
- [ ] Fix one end of the 1 kg load cell to a rigid base with clamps or zip ties.
- [ ] Secure the SG92R servo to the free end of the load cell.
- [ ] Attach the blunt probe to the servo horn.
- [ ] Position the clear authorized practice lock near the probe.

### Step 3: Stream Force Data to the Mac

- [ ] Switch the HX711 to its faster sample rate.
- [ ] Create the Python monitor files with Claude Code.
- [ ] Stream force in monitor-only mode to expose the open control loop.
- [ ] Keep the switched 3xAA battery holder turned off.
- [ ] Locate the RATE switch on the HX711 board.
- [ ] Move the RATE switch to H.
- [ ] Disconnect the USB-C cable from the XIAO ESP32-C3.
- [ ] Reconnect the data-capable USB-C cable to reboot the board.

### Step 4: Run Claude’s Supervised Control Loop

- [ ] Start supervised mode with session-only API access.
- [ ] Inspect each constrained decision sent to the ESP32.
- [ ] Prove the local safety layers with a dry run away from the lock.
- [ ] Return to the active Terminal session from your monitor-only test.
- [ ] Press Ctrl+C to park the servo and close the monitor-only connection.
- [ ] Switch off the servo battery holder.
- [ ] Position the probe away from the practice lock.
- [ ] Replace your-api-key-here in the first command with your personal API key.

### Step 5: Capture a One-Pin Evidence Run

- [ ] Prepare an authorized clear practice lock for the one-pin run.
- [ ] Run the supervised loop for approximately 30 seconds.
- [ ] Preserve a synchronized evidence package from the trial.
- [ ] Switch off the servo battery holder.
- [ ] Remove any tension tool from the lock.
- [ ] Confirm that you own the clear practice lock or have explicit permission from its owner.
- [ ] Check that local law allows this activity.
- [ ] Secure the rig base with your existing mounting materials.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs an ESP32, a force sensor, and servos.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/96d96b53-ced0-4139-a432-a6749da2f716> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
