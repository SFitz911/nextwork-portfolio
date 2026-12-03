# Video Editing with Claude x Remotion

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-video-editing-with-claude-x-remotion](https://github.com/SFitz911/nextwork-video-editing-with-claude-x-remotion) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/46c13d3b-662d-4995-982c-845625a17082) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Video Editing with Claude x Remotion](https://nextwork.ai/projects/46c13d3b-662d-4995-982c-845625a17082) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Create animated lower-thirds and title cards overlaid on real video footage.*

**Category:** Learning › Content Creation  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account; source video footage and AI video-editing tools, which I can't use or create from this setup.

## Overview

Create animated lower-thirds and title cards overlaid on real video footage. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A working animated lower-third and title card with slide-in, scale, and fade effects driven by frame-based interpolation.
- A reusable design system controlled by a single config file for colors, fonts, and animation timing.
- A rendered MP4 video with your motion graphics overlaid on real footage, exported entirely from code.
- Secret Mission: Animate a split-screen transition where your video slides down at the 5-second mark to reveal a diagram in the top third.

## Skills & tools

Claude Code, Remotion, React, Motion graphics

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Install Node.js and Claude Code
2. Set Up Your Remotion Project
3. Build Your First Animated Lower Third
4. Create a Customizable Design System
5. Overlay Your Design System on Real Video
6. Render and Export to MP4
7. Prompt New Compositions with Claude Code

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-video-editing-with-claude-x-remotion/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/46c13d3b-662d-4995-982c-845625a17082>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Install Node.js and Claude Code

- [ ] Install Node.js and verify it's working.
- [ ] Install Claude Code and sign in with your account.
- [ ] Confirm Claude Code responds to commands.
- [ ] Press Cmd+Space (macOS) or the Windows key (Windows) to open your search bar.
- [ ] Type Terminal and press Enter to open it.
- [ ] Check if Node.js is already installed by running this command:
- [ ] Open nodejs.org in your browser.
- [ ] Click the Get Node.js button.

### Step 2: Set Up Your Remotion Project

- [ ] Scaffold a new Remotion project with TailwindCSS and Agent Skills.
- [ ] Install project dependencies and launch Remotion Studio.
- [ ] Start Claude Code in your project directory.
- [ ] Move to your Desktop by running this command:
- [ ] Scaffold a new Remotion project by running this command:
- [ ] You'll first see a message asking to install the create-video package. Enter y and press Enter to proceed.
- [ ] The scaffold wizard then asks several project setup questions:
- [ ] For Template, use the arrow keys to highlight Blank and press Enter.

### Step 3: Build Your First Animated Lower Third

- [ ] Prompt Claude Code to generate an animated lower-third component with your name.
- [ ] Preview the AI-generated animation in Remotion Studio.
- [ ] Iterate on the design with follow-up prompts.
- [ ] In your Claude Code terminal, type the following prompt and press Enter:
- [ ] Wait for Claude Code to finish writing the files. You'll see it create the component and update the Root file in your terminal output.
- [ ] Switch to your browser where Remotion Studio is open at http://localhost:3000.
- [ ] Click the left panel icon in the top-right corner of the Studio (the leftmost of the two square icons next to Help).
- [ ] This pops out a left-hand sidebar. Click LowerThird.

### Step 4: Create a Customizable Design System

- [ ] Prompt Claude Code to create a centralized theme config file.
- [ ] Prompt a TitleCard component that uses the theme.
- [ ] Test instant customization by prompting a theme overhaul.
- [ ] In your Claude Code terminal, type the following prompt and press Enter:
- [ ] Wait for Claude Code to finish creating the theme file and updating LowerThird.
- [ ] Navigate back to Remotion Studio at http://localhost:3000 and refresh the page.
- [ ] Click LowerThird in the left sidebar and press play. It should still animate correctly, now powered by the theme config.
- [ ] Prompt Claude Code with:

### Step 5: Overlay Your Design System on Real Video

- [ ] Prompt Claude Code to create a video overlay composition with real footage.
- [ ] Preview the layered graphics playing on top of video in Remotion Studio.
- [ ] Iterate on the timing and layout with follow-up prompts.
- [ ] Choose your video source below, then prompt Claude Code by copying the matching prompt and pressing Enter:
- [ ] Find the video file on your computer (check Downloads or your Desktop).
- [ ] Rename it to something short with no spaces, like my-video.mp4.
- [ ] Open Finder (macOS) or File Explorer (Windows).
- [ ] Navigate to your Remotion project folder on your Desktop.

### Step 6: Render and Export to MP4

- [ ] Prompt Claude Code to create an animated diagram composition.
- [ ] Add images to each node in your diagram.
- [ ] Overlay your diagram animation on real video.
- [ ] How a pizza order works (order placed, kitchen prepares, oven bakes, delivery).
- [ ] How a website loads (you click a link, server responds, page appears).
- [ ] A morning routine (wake up, shower, breakfast, leave).
- [ ] How a message gets sent (you type, phone sends, friend receives).
- [ ] Write your own prompt describing the diagram you want. Mention that nodes should appear one at a time with arrows drawing between them. Here's an example:

### Step 7: Prompt New Compositions with Claude Code

- [ ] Render your VideoOverlay composition to a real MP4 file.
- [ ] Open and verify the rendered video plays correctly with overlays.
- [ ] Make sure VideoOverlay is selected in the left sidebar of Remotion Studio.
- [ ] Click the Render button in the bottom right corner of the Studio.
- [ ] Leave the default settings (H.264 codec, out/ output folder). Click Render video.
- [ ] Wait for the render to complete. You should see a green success indicator and the output file path in the render panel.
- [ ] If you see a network error, the render needs to download the BigBuckBunny video. Make sure you have an internet connection.
- [ ] If the render crashes with an out-of-memory error, close other apps to free up RAM.

### Step 8: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The guide drives Remotion through Claude Code over real footage.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/46c13d3b-662d-4995-982c-845625a17082> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
