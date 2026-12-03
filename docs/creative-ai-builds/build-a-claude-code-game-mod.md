# Build a Claude Code Game Mod

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-claude-code-game-mod](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Claude Code Game Mod](https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a Claude Code mod that opens a typing game during each main turn.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a Claude Code mod that opens a typing game during each main turn. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- An automatic typing sprint that opens when turn.start detects a main Claude turn. You can play during the wait.
- A visible finish signal that opens when turn.complete fires. Safari shows Claude is done when the main turn ends.
- A persistent best score powered by localStorage. Your personal record survives normal Safari reloads and window closes.
- Secret Mission: A zipped plugin that a friend loads for one session. Your proof screenshot captures the game beside an active Claude Code turn.

## Skills & tools

Claude Code plugins, Hooks, JavaScript, localStorage

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Qualify Your Mac and Set Up Ghostty
2. Play Intermission and Decode Its Hooks
3. Create Your First Working Mod
4. Add the Completion-Aware Typing Game
5. Persist the High Score and Validate

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Qualify Your Mac and Set Up Ghostty

- [ ] Confirm that your Mac runs macOS 15 or later.
- [ ] Get Ghostty version 1.4.0 running from /Applications.
- [ ] Prepare ~/projects with a compatible Claude Code session.
- [ ] Click the Apple menu in the top-left corner of your screen.
- [ ] Select About This Mac.
- [ ] Continue to the Ghostty setup below.
- [ ] Press Cmd+Space to open macOS search.
- [ ] Type Software Update into the search field.

### Step 2: Play Intermission and Decode Its Hooks

- [ ] Install Intermission 0.1.5 from its marketplace.
- [ ] Experience Doom during a main Claude turn.
- [ ] Group the seven hook events by their roles.
- [ ] Continue in the Claude Code session inside Ghostty.
- [ ] Add Intermission from its marketplace and switch it on by entering these commands one at a time:
- [ ] Wait for the installation to finish.
- [ ] Confirm that Claude Code shows Intermission as enabled.
- [ ] Compare both slash commands with the block above.

### Step 3: Create Your First Working Mod

- [ ] Scaffold the source folder for your while-you-wait mod.
- [ ] Validate the generated plugin structure.
- [ ] Trigger the start hook in a development session.
- [ ] Switch back to Claude Code in the Ghostty session from earlier.
- [ ] Review each requested file path if Claude Code asks for permission.
- [ ] Approve each request that stays inside ~/projects/while-you-wait.
- [ ] Submit this scaffold request:
- [ ] The plugin manifest in .claude-plugin/plugin.json gives the mod its identity.

### Step 4: Add the Completion-Aware Typing Game

- [ ] Connect the start hook to a playable typing game.
- [ ] Add a completion hook that renders the finished state.
- [ ] Verify that the input locks when Claude finishes.
- [ ] Switch back to the Claude Code development session from the previous step.
- [ ] Ask Claude to build both game states by sending this prompt:
- [ ] The turn.start hook replaces the token with working. It writes the result to index.html.
- [ ] The turn.complete hook replaces the token with done. It writes the result to done.html.
- [ ] The e.agentId === undefined check keeps both hooks focused on the main conversation.

### Step 5: Persist the High Score and Validate

- [ ] Add persistent storage to the best-score display.
- [ ] Test the saved score across later game renders.
- [ ] Validate the finished plugin.
- [ ] Switch back to the Claude Code session from earlier.
- [ ] Ask Claude to update game/index.html by entering this prompt:
- [ ] The BEST_KEY value gives every game render one shared storage address.
- [ ] The loadBest() function retrieves the saved value when the page loads.
- [ ] The saveBest() function stores a new value when the current score beats the previous best.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The mod hooks into a live Claude Code session (turn.start / turn.complete events).

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
