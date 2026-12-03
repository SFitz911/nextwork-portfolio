# Build a Jev Model Router for Claude Code

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-jev-model-router-for-claude-code](https://github.com/SFitz911/nextwork-build-a-jev-model-router-for-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/e315e12d-76d8-4a62-b4a7-19bdcf42878c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Jev Model Router for Claude Code](https://nextwork.ai/projects/e315e12d-76d8-4a62-b4a7-19bdcf42878c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Jev to choose Haiku or Sonnet, then dispatch the task in Claude Code.*

**Category:** Learning › Claude Code  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account; a Jev account and API key, which I can't use or create from this setup.

## Overview

Use Jev to choose Haiku or Sonnet, then dispatch the task in Claude Code. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A reusable model router that compares routine and reasoning paths for any task you submit.
- Visible confidence and risk gates that stop ambiguous or consequential work before execution.
- An executable routing workflow that delegates accepted tasks to a Haiku or Sonnet worker.
- Secret Mission: Add a read-only review worker that can inspect code without changing project files.

## Skills & tools

Model routing, Claude Haiku/Sonnet, Jev, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Verify the Decision Environment
2. Build the Naive Model Router
3. Add Confidence-Gated Fallback
4. Persist the Daily Review Workflow

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-jev-model-router-for-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/e315e12d-76d8-4a62-b4a7-19bdcf42878c>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Verify the Decision Environment

- [ ] Create the project folder and confirm Claude Code runs.
- [ ] Install the TypeSafe skill.
- [ ] Save your credential and check one live Jev response.
- [ ] Move to your Desktop by running this command
- [ ] Create the jev-decision-agent folder and move into it by running:
- [ ] Move to your Desktop in PowerShell by running
- [ ] Create the jev-decision-agent folder and move into it by running:
- [ ] Confirm PowerShell is inside the new folder by running:

### Step 2: Build the Naive Model Router

- [ ] Create the /model-route skill.
- [ ] Define routine and reasoning routes.
- [ ] Test an ambiguous task and inspect the report.
- [ ] Return to the active Claude Code prompt.
- [ ] Create the first part of the router skill by submitting the prompt below:
- [ ] The frontmatter registers the manual /model-route skill.
- [ ] The provider rules select OpenRouter or the direct TypeSafe route from the available credential.
- [ ] The argument check stops an empty request before it reaches Jev.

### Step 3: Add Confidence-Gated Fallback

- [ ] Add a route for tasks that need clarification.
- [ ] Measure confidence and irreversible risk.
- [ ] Send unsafe decisions to human review.
- [ ] Replace the opening of the existing skill by submitting this prompt to Claude Code:
- [ ] Approve the replacement if Claude Code requests permission.
- [ ] Confirm the change summary shows an update to .claude/skills/model-route/SKILL.md.
- [ ] Give the router the evidence its safety gates need by adding three decision signals with this prompt:
- [ ] needs_clarification gives Jev a safe choice when a task omits essential details, such as the affected file or expected result. The later gate sends this choice to human_review instead of forcing a model route.

### Step 4: Persist the Daily Review Workflow

- [ ] Create two workers with your chosen model aliases.
- [ ] Connect each accepted route to its worker.
- [ ] Run one routine task and one reasoning task.
- [ ] Choose the routine worker's model: haiku.
- [ ] Choose the reasoning worker's model: sonnet.
- [ ] Create both worker definitions with your choices by submitting this prompt:
- [ ] The routine-worker uses haiku for localized, reversible work.
- [ ] The reasoning-worker uses sonnet for cross-cutting decisions.

### Step 5: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/e315e12d-76d8-4a62-b4a7-19bdcf42878c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
