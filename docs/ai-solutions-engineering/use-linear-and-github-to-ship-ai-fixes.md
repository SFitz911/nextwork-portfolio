# Use Linear and GitHub to Ship AI Fixes

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-use-linear-and-github-to-ship-ai-fixes](https://github.com/SFitz911/nextwork-use-linear-and-github-to-ship-ai-fixes) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/526c4380-2b6d-4a0e-ae72-0aa18af3388c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Use Linear and GitHub to Ship AI Fixes](https://nextwork.ai/projects/526c4380-2b6d-4a0e-ae72-0aa18af3388c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Turn a Linear incident into a tested AI-generated GitHub pull request.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs a Linear workspace; a Gemini API key, which I can't use or create from this setup.

## Overview

Turn a Linear incident into a tested AI-generated GitHub pull request. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- One-file AI repair that limits Gemini's proposal to one existing checkout-api service file.
- Test-gated delivery that opens exactly one GitHub pull request only after the repository tests pass.
- Human-controlled incident progress where the incident stays in Fixing for review, with one Fix PR opened: comment.
- Secret Mission: Add a read-only Linear MCP lookup that inserts an Earlier incidents in Linear: section into each routing brief.
- Connect the Triage Workflow to Linear
- Deploy Linear Triage to Cloud Run

## Skills & tools

Linear, GitHub PRs, Test-gated AI fixes

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Fix Repository and GitHub Access
2. Configure the Linear Pull Request Lifecycle
3. Build the Test-Gated Fix Path
4. Redeploy and Open the Fix Pull Request

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-use-linear-and-github-to-ship-ai-fixes/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/526c4380-2b6d-4a0e-ae72-0aa18af3388c>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Fix Repository and GitHub Access

- [ ] Create your own GitHub repository from the service template.
- [ ] Create a fine-grained token with access to that repository.
- [ ] Configure the local variables and cloud secret for the workflow.
- [ ] Open the triage-services template repository .
- [ ] Click Use this template above the file list.
- [ ] Select Create a new repository.
- [ ] Select your personal GitHub account from the Owner menu.
- [ ] Enter triage-services in the Repository name field.

### Step 2: Configure the Linear Pull Request Lifecycle

- [ ] Connect Linear only to your learner-owned GitHub repository.
- [ ] Map opened pull requests to Fixing.
- [ ] Map merged pull requests to Done without adding review automation.
- [ ] Return to Linear.
- [ ] Open Settings from your workspace menu.
- [ ] Select Integrations in the settings sidebar.
- [ ] Select GitHub.
- [ ] Click Enable.

### Step 3: Build the Test-Gated Fix Path

- [ ] Build a fixer that permits one existing service file to change.
- [ ] Insert a deferred fix node after the approval gate.
- [ ] Prove the complete workflow passes its local test suite.
- [ ] In Google Cloud Shell, use the editor to open ~/langgraph-triage-linear/app.py.
- [ ] Search build_graph for approval_gate.
- [ ] Follow the outgoing edge from approval_gate to identify its next node.
- [ ] Use the editor's new-file control to create fixer.py inside ~/langgraph-triage-linear.
- [ ] Add the imports, patch schema, configuration check, and package-name conversion by pasting this first chunk:

### Step 4: Redeploy and Open the Fix Pull Request

- [ ] Redeploy the triage-receiver service without replacing its existing configuration.
- [ ] Approve the displayed checkout-api action for INC-2041 once in Linear.
- [ ] Verify one tested pull request in GitHub for human review.
- [ ] Open a Google Cloud Shell terminal and move into the project folder by running:
- [ ] Publish the new revision with its repository setting plus secret mapping by running:
- [ ] The --source . argument packages the current folder as the source for a new revision.
- [ ] The --region=us-central1 argument targets the existing service region.
- [ ] The --update-env-vars argument sets only GITHUB_REPO, to your triage-services repository.

### Step 5: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/526c4380-2b6d-4a0e-ae72-0aa18af3388c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
