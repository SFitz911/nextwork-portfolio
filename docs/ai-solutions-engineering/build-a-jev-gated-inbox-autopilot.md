# Build a Jev-Gated Inbox Autopilot

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-jev-gated-inbox-autopilot](https://github.com/SFitz911/nextwork-build-a-jev-gated-inbox-autopilot) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/bea79b47-5345-4f7b-982c-f34ab779524b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Jev-Gated Inbox Autopilot](https://nextwork.ai/projects/bea79b47-5345-4f7b-982c-f34ab779524b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Test Jev’s typed decisions, confidence, and guardrails in a live inbox agent.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 📝 Documented only. This project needs an n8n account wired to Google OAuth; a Jev account; a Telegram bot; a Google Workspace account (Gmail, Calendar, Docs, Sheets), which I can't use or create from this setup.

## Overview

Test Jev’s typed decisions, confidence, and guardrails in a live inbox agent. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🔍 A typed n8n decision output where you inspect the category choice, probabilities, confidence, urgency, and real-person estimate for a live email.
- 📨 A three-message stress test that shows how Jev responds to clear, mixed-intent, and vague email evidence.
- 🚦 A confidence-gated inbox agent that acts on supported decisions and sends weak decisions to Autopilot/Unsure for review.
- 🚨 Secret Mission: Configure the existing Telegram Alert node so urgent human-written emails send evidence to your private bot chat.
- Gmail: A Gmail account for receiving and organizing the controlled test messages.
- n8n Cloud: An n8n Cloud workspace for building and running the workflow.
- TypeSafe access: Step 1 includes the direct Jev setup path and the required credit option.
- Optional Telegram extension: The Secret Mission includes the account, bot, and credential setup if you choose to add alerts.

## Skills & tools

n8n, Jev typed decisions, Gmail, Confidence gating

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Connect n8n, Gmail, Jev, and Telegram
2. Get a Typed Decision from Jev
3. Replace the Sample with a Real Gmail Message
4. Add Guardrails and Publish the Autopilot

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-jev-gated-inbox-autopilot/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/bea79b47-5345-4f7b-982c-f34ab779524b>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Connect n8n, Gmail, Jev, and Telegram

- [ ] Import the complete workflow from its versioned URL.
- [ ] Deactivate the optional Telegram alert.
- [ ] Connect Gmail and direct TypeSafe credentials.
- [ ] Open the official n8n website .
- [ ] Click Get Started for free.
- [ ] Create your 14-day n8n Cloud trial workspace.
- [ ] Complete the signup flow.
- [ ] Click the + icon in the workspace to create a new workflow.

### Step 2: Get a Typed Decision from Jev

- [ ] Inspect the imported n8n capture and classification nodes.
- [ ] Run one controlled email through the workflow.
- [ ] Read the category, urgency, real-person, and usage fields.
- [ ] Gmail Trigger captures one unread test email.
- [ ] Normalize Email keeps the message ID, sender, subject, and body in a predictable shape.
- [ ] Ask Jev returns category, urgency, and real-person evidence.
- [ ] The confidence gate decides whether the workflow acts or sends the message for review.
- [ ] Open Gmail Trigger on the workflow canvas.

### Step 3: Replace the Sample with a Real Gmail Message

- [ ] Use the clear-message result from Step 2 as your baseline.
- [ ] Run a vague message through the imported workflow.
- [ ] Compare the category evidence before relying on the result.
- [ ] Compose a new Gmail message to the connected inbox.
- [ ] Set recipient to yourself
- [ ] Enter NW-TRIAGE-TEST Vague in the Subject field.
- [ ] Copy the following message into the email body:
- [ ] Send the prepared email.

### Step 4: Add Guardrails and Publish the Autopilot

- [ ] Set the Gmail Trigger's automatic polling safety cap.
- [ ] Publish a credential-complete workflow.
- [ ] Prove automatic labeling, archiving, and review routing across five live messages.
- [ ] Open Gmail Trigger on the workflow canvas.
- [ ] Change Max Emails per Poll from 1 to 50.
- [ ] Keep Simplify off.
- [ ] Return to the workflow canvas.
- [ ] Return to the workflow editor.

### Step 5: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. It works on my own personal data and accounts, which I keep out of a public learning portfolio.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/bea79b47-5345-4f7b-982c-f34ab779524b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
