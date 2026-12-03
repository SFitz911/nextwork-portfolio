# Run a Stateful Agent on Agent Substrate

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-run-a-stateful-agent-on-agent-substrate](https://github.com/SFitz911/nextwork-run-a-stateful-agent-on-agent-substrate) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/ac04a70c-17f1-497a-8533-e2875ffd56ab) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Run a Stateful Agent on Agent Substrate](https://nextwork.ai/projects/ac04a70c-17f1-497a-8533-e2875ffd56ab) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Run local agents that suspend, resume, and diagnose a Kubernetes app.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs the Agent Substrate platform and its model access, which I can't use or create from this setup.

## Overview

Run local agents that suspend, resume, and diagnose a Kubernetes app. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A live operations view that shows how a WorkerPool shares ready workers across agent chats.
- A read-only diagnosis that identifies the misspelled image behind a broken web Deployment.
- A stateful scale-to-zero proof where the same Actor returns from a snapshot on replacement capacity with its earlier conversation intact.
- Secret Mission: Add four more agents to compare five chats against the smaller number of busy workers in the live savings table.
- A Google account for Google AI Studio .
- A macOS, Linux, or Windows computer with WSL 2. It needs at least 4 CPUs, 6 GB of memory available to Docker , and about 10 GB of free disk space.
- No previous Kubernetes experience.

## Skills & tools

Kubernetes, Stateful agents, Snapshots

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Launch Your Local Agent Platform
2. Build Your Troubleshooting Agent
3. Diagnose the Broken Deployment
4. Replace Workers and Resume the Actor

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-run-a-stateful-agent-on-agent-substrate/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/ac04a70c-17f1-497a-8533-e2875ffd56ab>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Launch Your Local Agent Platform

- [ ] Prepare Docker for the setup script's host checks.
- [ ] Clone the starter repository and protect your Gemini API key.
- [ ] Launch the local cluster and inspect its ready worker capacity.
- [ ] Follow the Docker Desktop installation guide for macOS if Docker Desktop is missing.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Docker Desktop in Spotlight.
- [ ] Press Enter to start Docker Desktop.
- [ ] Wait until Docker Desktop reports that it is running.

### Step 2: Build Your Troubleshooting Agent

- [ ] Create ops-buddy in the kagent namespace.
- [ ] Configure its shared template plus harness.
- [ ] Confirm its golden snapshot is ready without creating a chat Actor.
- [ ] Switch back to the browser tab showing the kagent UI at http://localhost:8080.
- [ ] Select Agents in the navigation.
- [ ] Click New Agent.
- [ ] Enter ops-buddy in the Name field.
- [ ] Select kagent in the Namespace field.

### Step 3: Diagnose the Broken Deployment

- [ ] Deploy the web workload and inspect its pod state.
- [ ] Enable request polling and run a two-message diagnosis with ops-buddy.
- [ ] Confirm that the chat Actor suspends with saved state and free worker capacity.
- [ ] Switch back to your Terminal
- [ ] Create the web Deployment by running this command:
- [ ] The create deployment web portion adds a Deployment named web to your local cluster.
- [ ] The --image=nginx:1.27-alpne value tells Kubernetes which container image the Deployment should run.
- [ ] Inspect the pod state by running this command:

### Step 4: Replace Workers and Resume the Actor

- [ ] Replace the original worker pods and confirm the pool recovers.
- [ ] Resume the same Actor and continue its diagnosis across two follow-up messages.
- [ ] Correct the image tag and verify the replacement pod is running.
- [ ] Return to the terminal from earlier inside the agent-substrate-kagent-nextwork repository.
- [ ] List the current runtime state by running this command:
- [ ] The workers section gives you the original pod names to compare later.
- [ ] The Actor should still show SUSPENDED because you have not sent another message.
- [ ] The capacity summary shows a ready worker is available for the next request.

### Step 5: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/ac04a70c-17f1-497a-8533-e2875ffd56ab> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
