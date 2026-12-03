# Build a Private Home Assistant Brain

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-private-home-assistant-brain](https://github.com/SFitz911/nextwork-build-a-private-home-assistant-brain) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/dea8cc08-8c80-440b-a343-8891b215ec77) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Private Home Assistant Brain](https://nextwork.ai/projects/dea8cc08-8c80-440b-a343-8891b215ec77) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Run a local Home Assistant voice pipeline and prepare an Echo Dot safety brief.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Run a local Home Assistant voice pipeline and prepare an Echo Dot safety brief. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- Demonstrate a working smart-home brain when a typed Assist command changes the virtual Workshop Light on the Home Assistant dashboard.
- Show a local voice pipeline with Speech-to-Phrase handling speech-to-text while Piper handles text-to-speech.
- Use a Claude-reviewed safety brief to decide when the D9N29T Echo conversion must stop.
- Secret Mission: Add a custom private-workshop sentence that toggles the virtual light and returns a custom confirmation.

## Skills & tools

Home Assistant, Local voice pipeline, Privacy

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Launch Home Assistant OS
2. Create Your First Controllable Device
3. Identify the Missing Voice Engines
4. Build the Local Assist Pipeline
5. Create the Echo Safety Brief

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-private-home-assistant-brain/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/dea8cc08-8c80-440b-a343-8891b215ec77>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Launch Home Assistant OS

- [ ] Identify your Mac architecture.
- [ ] Install the matching VirtualBox package.
- [ ] Launch the matching Home Assistant OS virtual machine.
- [ ] Click the Apple menu in the top-left corner of your screen.
- [ ] Select About This Mac.
- [ ] Identify whether the Mac summary shows an Intel processor or Apple silicon.
- [ ] Record your Mac architecture here: Intel or Apple silicon.
- [ ] Open the official VirtualBox downloads page .

### Step 2: Create Your First Controllable Device

- [ ] Complete Home Assistant onboarding with a local owner account.
- [ ] Create an Assist-exposed Toggle helper named Workshop Light.
- [ ] Turn on Workshop Light through typed Assist.
- [ ] Return to the browser tab showing http://homeassistant.local/.
- [ ] Leave the tab open if you still see Preparing Home Assistant.
- [ ] Select Create my smart home when the welcome screen loads.
- [ ] Enter your name in the local owner account form.
- [ ] Choose a username for your local owner account.

### Step 3: Identify the Missing Voice Engines

- [ ] Review the three stages available in a new voice assistant.
- [ ] Check whether the audio stages have local providers.
- [ ] Record what the current setup can process.
- [ ] The Conversation agent interprets text. It chooses the home-control action.
- [ ] The Speech-to-text stage turns incoming audio into text for the conversation agent.
- [ ] The Text-to-speech stage turns the response into audio for a speaker.
- [ ] Select Settings in the Home Assistant sidebar.
- [ ] Select Voice assistants to view the current assistant configuration.

### Step 4: Build the Local Assist Pipeline

- [ ] Run Speech-to-Phrase and Piper as Home Assistant OS apps.
- [ ] Add both local voice services through Wyoming.
- [ ] Build a Private Echo pipeline that turns off Workshop Light in Debug.
- [ ] Switch back to the Home Assistant dashboard from earlier.
- [ ] Select Settings in the left sidebar.
- [ ] Select Apps.
- [ ] Select Install app.
- [ ] Select Speech-to-Phrase from the app catalog.

### Step 5: Create the Echo Safety Brief

- [ ] Ask Claude Chat to explain the canonical source under strict read-only limits.
- [ ] Correct the draft against the canonical device page.
- [ ] Record safe follow-on paths for Intel Macs and Apple silicon Macs.
- [ ] Run no rooting command during this project.
- [ ] Make no hardware change to the Echo.
- [ ] Open the canonical D9N29T device page in your Mac browser.
- [ ] Locate the Requirements heading on the device page.
- [ ] Select only the text under the Requirements heading.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs a Home Assistant host with a microphone and an Echo Dot.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/dea8cc08-8c80-440b-a343-8891b215ec77> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
