# Build an MHS-Inspired Light Lab

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-an-mhs-inspired-light-lab](https://github.com/SFitz911/nextwork-build-an-mhs-inspired-light-lab) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an MHS-Inspired Light Lab](https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a bounded Arduino light lab with Claude Code and repeatable measurements.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a bounded Arduino light lab with Claude Code and repeatable measurements. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A three-command light rig that lets you set an allowed LED brightness from Terminal. You can read the photoresistor or stop the LED on demand.
- A deterministic safety boundary that rejects brightness requests above 180. The LED also shuts itself off after 10 seconds.
- Repeatable evidence from two trials, captured as 50 measurements in results.csv. You can inspect uncertainty in light_response.png. You can share a measured conclusion from REPORT.md.
- An optional Secret Mission: Diagnose a hidden physical fault using only bounded observations from the existing three-command interface.

## Skills & tools

Arduino, Measurement, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Mac and Wire the Light Rig
2. Program the Arduino Protocol
3. Build and Test the Bounded Driver
4. Plan the Repeatable Experiment
5. Run, Plot, and Report the Experiment

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-an-mhs-inspired-light-lab/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Mac and Wire the Light Rig

- [ ] Prepare the three Mac applications required by the light lab.
- [ ] Create an isolated Python workspace for the driver.
- [ ] Wire the LED actuator circuit plus the photoresistor sensor circuit.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Terminal into Spotlight.
- [ ] Press Enter to open Terminal.
- [ ] Check your current Python version by running this command:
- [ ] Open the Python 3.15.2 release page in your browser.

### Step 2: Program the Arduino Protocol

- [ ] Have Claude Code create the three-command Arduino firmware.
- [ ] Upload the firmware to the connected Uno or classic Nano.
- [ ] Verify the LED and photoresistor through Serial Monitor.
- [ ] The firmware defines LED_PIN as 9.
- [ ] The firmware defines LIGHT_PIN as A0.
- [ ] Each serial command ends with a newline and uses 115200 baud.
- [ ] The SET 0..255 behavior writes an allowed PWM brightness and returns OK SET with the accepted value.
- [ ] The READ behavior samples the sensor and returns LIGHT with the reading.

### Step 3: Build and Test the Bounded Driver

- [ ] Build a persistent local bridge and three-command client.
- [ ] Experience the missing safety boundary at full brightness.
- [ ] Enforce a brightness ceiling and automatic stop in the bridge.
- [ ] Ask Claude Code to create the first version of bridge.py inside ~/mhs-light-lab.
- [ ] Specify that the bridge opens the Arduino serial port once.
- [ ] Specify that the bridge listens only on 127.0.0.1:8765 for newline-delimited JSON requests.
- [ ] Specify that this first version accepts only set_brightness, read_light, and stop actions.
- [ ] Specify that this first version allows brightness values from 0 through 255 without an automatic stop timer.

### Step 4: Plan the Repeatable Experiment

- [ ] Define the hypothesis and experimental variables.
- [ ] Review the controls and repeated measurement schedule.
- [ ] Limit Claude to the approved experiment script.
- [ ] Switch back to Claude Code from earlier.
- [ ] Remind Claude that it cannot invoke device_client.py or operate the hardware yet.
- [ ] Ask Claude to create EXPERIMENT.md inside ~/mhs-light-lab with a testable hypothesis about the sensor response.
- [ ] Require EXPERIMENT.md to identify brightness as the independent variable.
- [ ] Require the plan to identify the photoresistor ADC reading as the dependent variable.

### Step 5: Run, Plot, and Report the Experiment

- [ ] Create the deterministic experiment runner.
- [ ] Inspect repeated measurements through error bars.
- [ ] Write a one-paragraph report grounded in the data.
- [ ] The program imports send_request from device_client so every hardware action passes through the deterministic bridge.
- [ ] The constants define five brightness levels across two complete trials.
- [ ] Each brightness level produces five sensor readings.
- [ ] The cleanup path sends stop even when data collection exits early.
- [ ] The program saves 50 measurement rows to results.csv.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs an Arduino, LEDs, and a light sensor.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
