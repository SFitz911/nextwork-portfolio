# Deploy Linear Triage to Cloud Run

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-deploy-linear-triage-to-cloud-run](https://github.com/SFitz911/nextwork-deploy-linear-triage-to-cloud-run) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/c28b3e09-d609-4648-bd35-e22af1ec2cfc) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Deploy Linear Triage to Cloud Run](https://nextwork.ai/projects/c28b3e09-d609-4648-bd35-e22af1ec2cfc) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Deploy a signed Linear webhook receiver with durable Cloud Run workflows.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs a Google Cloud project with billing; a Linear workspace, which I can't use or create from this setup.

## Overview

Deploy a signed Linear webhook receiver with durable Cloud Run workflows. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🔏 A signed receiver on Cloud Run that rejects unsigned webhook requests.
- ⏯️ A restart-safe approval flow that resumes each team's approval gate from Cloud SQL.
- 🧾 An incident timeline in Linear, from findings to two approvals to a published runbook.
- 💎 Secret Mission: A duplicate-run check that proves a finished incident never starts twice.

## Skills & tools

Cloud Run, Cloud SQL, Webhook signing, LangGraph

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Verify the Existing Workflow
2. Secure the Webhook Receiver
3. Route Deliveries to Durable Threads
4. Deploy Cloud SQL Checkpoints
5. Run Triage from Linear

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-deploy-linear-triage-to-cloud-run/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/c28b3e09-d609-4648-bd35-e22af1ec2cfc>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Verify the Existing Workflow

- [ ] Resume the existing project environment in ~/langgraph-triage-linear.
- [ ] Confirm the inherited code boundary remains unchanged.
- [ ] Run the inherited test suite from the existing clone.
- [ ] Start building the Cloud SQL database in the background.
- [ ] Return to the Google Cloud console for your existing project.
- [ ] Use the Cloud Shell control in the top toolbar to start the terminal.
- [ ] Move into the existing clone by running this command:
- [ ] Activate the existing .venv and export the saved .env values by running these commands:

### Step 2: Secure the Webhook Receiver

- [ ] Generate the signing secret for webhook authentication.
- [ ] Build raw-body signature checks plus delivery deduplication.
- [ ] Serve health checks while rejecting unsigned webhook requests.
- [ ] Generate the signing secret in the active Cloud Shell terminal by running this command:
- [ ] Copy the generated value from the terminal.
- [ ] Open the existing .env file with the Cloud Shell file editor.
- [ ] Replace the value after LINEAR_WEBHOOK_SECRET= with the generated value.
- [ ] Press Cmd+S (macOS) or Ctrl+S (Windows) to save .env.

### Step 3: Route Deliveries to Durable Threads

- [ ] Classify incident triggers under local locks plus database-backed locks.
- [ ] Route approval decisions to the matching paused workflow gate.
- [ ] Preserve workflow checkpoints across local runs plus deployed instances.
- [ ] Switch back to receiver.py in the Cloud Shell editor.
- [ ] Add this context manager immediately below first_delivery():
- [ ] The lock stored in _thread_locks prevents overlapping work for one thread inside the current process.
- [ ] The DATABASE_URL check keeps local development on its existing path.
- [ ] The advisory lock uses the incident thread identifier as its key. Every connected instance therefore competes for the same lock.

### Step 4: Deploy Cloud SQL Checkpoints

- [ ] Confirm the Cloud SQL PostgreSQL 16 instance from Step 1 is running.
- [ ] Store exactly four runtime values as version-pinned secrets.
- [ ] Deploy the receiver with its database connection and scoped permissions.
- [ ] Confirm the new instance configuration by running this command:
- [ ] Check that billing is enabled for the existing Google Cloud project.
- [ ] Confirm that your account can create Cloud SQL resources in the selected project.
- [ ] Check whether an organization policy blocks resources in us-central1.
- [ ] If state shows PENDING_CREATE, wait a minute and run the command again.

### Step 5: Run Triage from Linear

- [ ] Register the deployed receiver as a signed Linear webhook.
- [ ] Start one fresh INC-2041 triage run from Linear.
- [ ] Approve both gates and verify one durable outcome.
- [ ] Copy the URL from the Service URL: line in Step 4's deploy output. If that output is gone, print the URL again by running this command:
- [ ] Append /linear/webhook to the copied URL.
- [ ] Record the complete endpoint here: https://triage-receiver-.../linear/webhook.
- [ ] Prepare the existing clone and export its saved environment by running:
- [ ] The first command returns your shell to the existing ~/langgraph-triage-linear clone.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. Cloud Run and Cloud SQL also cost money.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/c28b3e09-d609-4648-bd35-e22af1ec2cfc> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
