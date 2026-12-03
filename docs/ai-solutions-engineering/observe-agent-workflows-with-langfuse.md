# Observe Agent Workflows with Langfuse

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-observe-agent-workflows-with-langfuse](https://github.com/SFitz911/nextwork-observe-agent-workflows-with-langfuse) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/292ae7a1-55bb-4ab4-911c-ab1f55b31b90) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Observe Agent Workflows with Langfuse](https://nextwork.ai/projects/292ae7a1-55bb-4ab4-911c-ab1f55b31b90) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Add Langfuse tracing, scoring, dashboards, and alerts to LangGraph triage CLI.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs a Langfuse account; a Gemini API key, which I can't use or create from this setup.

## Overview

Add Langfuse tracing, scoring, dashboards, and alerts to LangGraph triage CLI. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A step-by-step trace that shows which specialist agent and tool ran for every start or resume command.
- A searchable failure trail that leads to metric_window and its exact Metrics backend timed out. message.
- A quality-and-cost dashboard that sends an automatic alert when the root-cause score falls.
- Secret Mission: Compare two versions of the analyst prompt by speed, text usage, cost, response count, and root-cause score.
- The starter repository includes the finished app from Triage Incidents with LangGraph , so you can start here.
- Basic experience with Python and the terminal.
- A Google Cloud account with billing enabled and permission to enable Vertex AI.

## Skills & tools

Langfuse, Tracing, LLM evaluation, Dashboards

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Cloud Shell and Langfuse
2. Trace Every Workflow Run
3. Attribute Traces and Debug Failures
4. Score Root-Cause Quality
5. Build a Quality and Cost Dashboard

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-observe-agent-workflows-with-langfuse/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/292ae7a1-55bb-4ab4-911c-ab1f55b31b90>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Cloud Shell and Langfuse

- [ ] Prepare a Google Cloud project with billing turned on for Vertex AI.
- [ ] Run the triage app before adding tracing.
- [ ] Create a Langfuse project and load its credentials into Cloud Shell.
- [ ] Open the Google Cloud console in your browser.
- [ ] Open the Manage resources page .
- [ ] Click Create Project.
- [ ] Enter Langfuse Triage Lab in the Project name field.
- [ ] Select your active account in the Billing account field.

### Step 2: Trace Every Workflow Run

- [ ] Create a tracing file that sends workflow activity to Langfuse.
- [ ] Connect every start and resume command to that file.
- [ ] Inspect one trace that shows each nested agent and tool action.
- [ ] Create telemetry.py in the project folder and open it in the editor by running:
- [ ] Add the Langfuse client helpers by pasting this code into telemetry.py:
- [ ] The tracing_enabled() check keeps the workflow runnable when no Langfuse public key is loaded.
- [ ] The langfuse_client() function creates one client for the command.
- [ ] The owning_team() function maps an alert to the team responsible for its service.

### Step 3: Attribute Traces and Debug Failures

- [ ] Trigger the built-in metrics failure.
- [ ] Trace the error to the failing metric_window observation.
- [ ] Resume the saved workflow and confirm it moves past the failure.
- [ ] Switch back to the terminal by clicking Open terminal in the Cloud Shell menu bar.
- [ ] Create the failing obs-002 run by running this command:
- [ ] Open the printed trace URL in Langfuse.
- [ ] Click the ⋮ menu above the observation tree, then set Min Level to ERROR.
- [ ] Open metric_window at the end of the red path, then check its Preview tab for the timeout status.

### Step 4: Score Root-Cause Quality

- [ ] Create a Python file that checks each diagnosis against the known answer.
- [ ] Score only the trace that creates a new analysis.
- [ ] Compare a complete investigation with one that skips deployment evidence.
- [ ] Create score.py in the project folder and open it in the editor by running:
- [ ] Paste this scoring logic into score.py.
- [ ] The ROOT_CAUSES dictionary connects each prepared test alert to its expected deployment ID.
- [ ] The root_cause_correct() function checks whether the diagnosis names that deployment ID.
- [ ] The score_run() function saves the result on the current trace as root_cause_correct.

### Step 5: Build a Quality and Cost Dashboard

- [ ] Build four charts for cost, speed, accuracy, and errors.
- [ ] Create a webhook automation that sends alerts to webhook.site.
- [ ] Send an alert when the root-cause score falls.
- [ ] Open Dashboards, click New dashboard, then create one named Triage quality and cost.
- [ ] Set the time range to Past 7 days in the dashboard header.
- [ ] For each widget below, click Add Widget, then Custom Chart. Set the fields listed, then click Save Widget.
- [ ] Add the cost widget: View: Observations.
- [ ] Metric: Total Cost (Sum).

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/292ae7a1-55bb-4ab4-911c-ab1f55b31b90> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
