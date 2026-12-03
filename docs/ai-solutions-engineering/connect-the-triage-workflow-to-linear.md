# Connect the Triage Workflow to Linear

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-connect-the-triage-workflow-to-linear](https://github.com/SFitz911/nextwork-connect-the-triage-workflow-to-linear) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/65ae18a6-092b-495e-9d52-009c49772c86) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Connect the Triage Workflow to Linear](https://nextwork.ai/projects/65ae18a6-092b-495e-9d52-009c49772c86) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Connect a LangGraph triage workflow to Linear with inspectable approvals.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs a Linear workspace; a Gemini API key, which I can't use or create from this setup.

## Overview

Connect a LangGraph triage workflow to Linear with inspectable approvals. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A visible incident journey through Triage, Investigating, Awaiting Approval, and Done, even when model wording varies.
- An inspectable approval record with one findings comment and one reusable sub-issue for each gated action.
- A synchronized runbook outcome where CLI approvals update sub-issues, complete the parent incident, and publish one final runbook comment.
- Secret Mission: Reject every pending team on a fresh incident, return the parent to Triage, and prove that no runbook is published.
- Complete Triage Incidents with LangGraph and Observe Agent Workflows with Langfuse before starting.
- Keep your existing Google Cloud Shell environment ready with the Google Cloud and Langfuse configuration from those projects.

## Skills & tools

LangGraph, Linear API, Human approvals

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Linear and the Starter Repository
2. Pick Up a Linear Incident
3. Publish Findings and Approval Work
4. Sync Decisions and Publish the Runbook

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-connect-the-triage-workflow-to-linear/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/65ae18a6-092b-495e-9d52-009c49772c86>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Linear and the Starter Repository

- [ ] Clone the starter repository and pass its existing tests.
- [ ] Create a Linear Free workspace and connect a personal API key.
- [ ] Configure the workspace and seed the first Linear incident.
- [ ] Open the Google Cloud console in your browser.
- [ ] Click Activate Cloud Shell in the top toolbar.
- [ ] If an Authorize Cloud Shell dialog appears, click Authorize.
- [ ] Wait for the terminal prompt. Startup usually takes a few seconds while Google prepares the session.
- [ ] Check the project ID shown in yellow in your terminal prompt. It should be the Google Cloud project you used in Observe Agent Workflows with Langfuse.

### Step 2: Pick Up a Linear Incident

- [ ] Extend the graph state with Linear issue context.
- [ ] Translate a Linear incident into graph input.
- [ ] Run the incident until the approval gates pause.
- [ ] Open app.py in the Google Cloud Shell Editor by running this command:
- [ ] Find the import telemetry line near the top of app.py.
- [ ] Replace that line with this import group:
- [ ] linear_api gives the graph access to the supplied deterministic client factory.
- [ ] INCIDENTS_TEAM identifies the Linear team whose incident state changes in this step.

### Step 3: Publish Findings and Approval Work

- [ ] Create one reusable approval sub-issue for every gated action.
- [ ] Publish the computed findings to the parent incident.
- [ ] Run a fresh incident until Linear shows the approval work.
- [ ] Open app.py in the Cloud Shell Editor by running this command:
- [ ] In app.py, add import hashlib directly below import argparse.
- [ ] Add import re directly below import operator.
- [ ] Find policy_check(), then add these approval helpers directly below it:
- [ ] The SHA-1 digest turns the team, service, and proposed action into a stable eight-character approval key.

### Step 4: Sync Decisions and Publish the Runbook

- [ ] Synchronize each terminal decision with its matching Linear approval sub-issue.
- [ ] Generate the final runbook or the safe rejection outcome.
- [ ] Approve every pending team and verify the completed incident in Linear.
- [ ] Open app.py in the Cloud Shell Editor by running this command:
- [ ] Find the existing approval_gate() function.
- [ ] Replace the entire function with the code below:
- [ ] The interrupt payload preserves the approval sub-issue's issue ID and internal issue ID.
- [ ] The selected decision maps to the matching Linear workflow state.

### Step 5: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/65ae18a6-092b-495e-9d52-009c49772c86> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
