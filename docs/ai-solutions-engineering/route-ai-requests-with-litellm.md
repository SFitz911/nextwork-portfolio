# Route AI Requests with LiteLLM

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-route-ai-requests-with-litellm](https://github.com/SFitz911/nextwork-route-ai-requests-with-litellm) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Route AI Requests with LiteLLM](https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Deploy a LiteLLM gateway that routes Gemini requests with Jev on Google Cloud.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs a Google Cloud project with billing; a Jev account; a Gemini API key, which I can't use or create from this setup.

## Overview

Deploy a LiteLLM gateway that routes Gemini requests with Jev on Google Cloud. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🚪 Live, authenticated AI gateway: Send requests through the deployed gateway and see the model responses it returns.
- 📊 Repeatable cost benchmark: Compare fixed-model requests with routed requests using the same prompt set.
- 🕵️‍♂️ Evidence-backed case study: Connect each routing choice to model selection, latency, classifier cost, and total spend.
- 💎 Secret Mission: Set a small virtual-key budget, exhaust it, and observe LiteLLM reject the next request with HTTP 422.
- Access to Google Cloud Shell from a billing-enabled Google Cloud project
- A TypeSafe AI account for your Jev API key.
- Basic familiarity with the gcloud CLI, Terraform, and Docker

## Skills & tools

LiteLLM, Model routing, Cost benchmarking, Google Cloud

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Cloud Shell and Credentials
2. Deploy the Gateway and Admin UI
3. Measure the Fixed-Model Baseline
4. Add Jev Routing in the Admin UI
5. Compare Routing, Latency, and Spend

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-route-ai-requests-with-litellm/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Cloud Shell and Credentials

- [ ] Start an authenticated Cloud Shell session for your billed Google Cloud project.
- [ ] Verify the built-in tools and install Terraform 1.16.5.
- [ ] Verify the TypeSafe API key and store it in Secret Manager.
- [ ] Open the Google Cloud console in your browser.
- [ ] Open the Manage resources page .
- [ ] Click Create Project.
- [ ] Enter LiteLLM Routing Lab in the Project name field.
- [ ] Select your active account in the Billing account field.

### Step 2: Deploy the Gateway and Admin UI

- [ ] Create a reproducible gateway stack and validate it before deployment.
- [ ] Connect the stored TypeSafe credential and publish the LiteLLM image.
- [ ] Deploy the gateway and capture a live Admin UI result.
- [ ] Switch back to the Cloud Shell terminal from earlier.
- [ ] Set up the litellm-gateway folder and its starter files by running these commands:
- [ ] Open .gitignore in the Cloud Shell Editor.
- [ ] Add the ignore rules by pasting this code:
- [ ] Open Dockerfile in the Cloud Shell Editor.

### Step 3: Measure the Fixed-Model Baseline

- [ ] Create a $1 virtual key restricted to gemini-flash.
- [ ] Build a reusable benchmark.py client.
- [ ] Run four benchmark cases and capture the fixed-model baseline.
- [ ] Switch back to the Cloud Shell terminal from the previous step.
- [ ] Keep screenshots away from the terminal while the master key is visible.
- [ ] Read the current master key by running this command:
- [ ] Copy the returned master key without adding spaces.
- [ ] Return to the Admin UI browser tab from the previous step.

### Step 4: Add Jev Routing in the Admin UI

- [ ] Map each complexity tier to a cost-appropriate model alias in config.yaml.
- [ ] Build and deploy a new gateway image containing the Jev router.
- [ ] Run the benchmark and capture the resolved model names.
- [ ] Return to the Cloud Shell Editor
- [ ] Open config.yaml inside the litellm-gateway folder.
- [ ] Add the router entry to the model_list above general_settings: by pasting this configuration:
- [ ] Open main.tf inside the litellm-gateway folder.
- [ ] Find this image_uri line:

### Step 5: Compare Routing, Latency, and Spend

- [ ] Compare the baseline and routed benchmark results.
- [ ] Trace one routed request through its classification records.
- [ ] Connect the routing decision to virtual-key spend.
- [ ] Return to the Cloud Shell Editor from earlier.
- [ ] Open benchmark-baseline.csv from the litellm-gateway file tree.
- [ ] Open benchmark-routed.csv in a second editor tab.
- [ ] Match the rows using the case column.
- [ ] Record each case where returned_model changed.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The deployed gateway also costs money.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
