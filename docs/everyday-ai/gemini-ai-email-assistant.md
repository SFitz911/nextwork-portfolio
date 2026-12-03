# Gemini AI Email Assistant

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-gemini-ai-email-assistant](https://github.com/SFitz911/nextwork-gemini-ai-email-assistant) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/51572738-9a67-4c79-83f6-47e3c5ad40cf) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Gemini AI Email Assistant](https://nextwork.ai/projects/51572738-9a67-4c79-83f6-47e3c5ad40cf) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build 3 Gmail automations using Gemini AI in Google Workspace Studio.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 📝 Documented only. This project needs a Google account with Gemini; a Google Workspace account (Gmail, Calendar, Docs, Sheets), which I can't use or create from this setup.

## Overview

Build 3 Gmail automations using Gemini AI in Google Workspace Studio. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A daily email digest flow that uses Gemini to summarize your unread messages and delivers the summary to Google Chat.
- A keyword-triggered auto-reply flow built from scratch that drafts a dynamic response whenever you receive an email containing a specific word.
- An AI-powered email triage flow where Gemini reads incoming emails, summarizes the content, and sends you a notification with a recommended action.
- Secret Mission: Add smart urgency filtering so Gemini only notifies you about emails that truly need your attention.

## Skills & tools

Google Workspace Studio, Gmail automation, Gemini

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Verify Your Workspace Studio Access
2. Create Your First Flow from a Template
3. Build a Keyword Auto-Reply Flow from Scratch
4. Build an AI-Powered Email Triage Flow with Gemini
5. Manage and Monitor Your Flows

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-gemini-ai-email-assistant/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/51572738-9a67-4c79-83f6-47e3c5ad40cf>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Verify Your Workspace Studio Access

- [ ] Sign into Workspace Studio and confirm you can see the Discover page.
- [ ] Enable Gmail smart features so AI steps can access your email.
- [ ] Tour the Workspace Studio interface to understand where everything lives.
- [ ] Open your browser and navigate to studio.workspace.google.com.
- [ ] Sign in with your Google Workspace account.
- [ ] You should see the Discover page with a "Describe a task for Gemini" box at the top and template cards below it.
- [ ] Open Gmail in a new browser tab.
- [ ] Click the gear icon in the top right corner.

### Step 2: Create Your First Flow from a Template

- [ ] Open the daily email summary template in the flow editor.
- [ ] Configure the schedule, AI recap, and Chat notification steps.
- [ ] Test run and activate your first flow.
- [ ] Navigate back to the Discover page in your studio workspace.
- [ ] Scroll down to view the templates available.
- [ ] Find and click the Get a daily summary of unread emails template.
- [ ] The flow editor opens with all steps already built for you.
- [ ] You should see three steps already configured.

### Step 3: Build a Keyword Auto-Reply Flow from Scratch

- [ ] Create a flow from scratch with an email keyword trigger.
- [ ] Add a Draft Reply step that uses variables for dynamic content.
- [ ] Test and activate your custom auto-reply flow.
- [ ] Navigate back to the Workspace Studio home page by clicking the Discover icon in the left navigation (or go to studio.workspace.google.com).
- [ ] Click New flow or Create from scratch to open a blank flow editor.
- [ ] For the starter, select When I get an email.
- [ ] Select Specific emails.
- [ ] In the Has the words field, enter a keyword relevant to your work (for example: Invoice).

### Step 4: Build an AI-Powered Email Triage Flow with Gemini

- [ ] Use Gemini's "Describe a task" input to auto-generate a flow.
- [ ] Refine the AI prompt to produce a summary and action classification.
- [ ] Test and activate your AI email triage flow.
- [ ] Navigate back to the Discover page by clicking the Workspace Studio logo or going to studio.workspace.google.com.
- [ ] Find the Describe a task for Gemini input box at the top of the page.
- [ ] Type the following prompt into the box: When I receive a new email, use Gemini to summarize it and identify if any action is needed, then send me a notification in Google Chat with the summary and suggested next step.
- [ ] Click Create.
- [ ] Click on the AI step in your flow (it may be labeled "Ask Gemini" or "Summarize").

### Step 5: Manage and Monitor Your Flows

- [ ] View and manage all your active flows from the My Flows dashboard.
- [ ] Check run history and troubleshoot failed steps using the Activity log.
- [ ] Edit your flows and verify changes with test runs before reactivating.
- [ ] From the Workspace Studio home page, click My flows in the left navigation.
- [ ] Confirm you can see all three flows listed: your daily email summary, your auto-draft invoice reply, and your AI email triage flow.
- [ ] Check that each flow shows a status of Active.
- [ ] Click Activity in the left navigation to see the run history for all your flows.
- [ ] Look at the status column for each run. You will see one of three indicators: Complete, In progress, or an error indicator.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. Workspace Studio flows run inside a Google Workspace account.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/51572738-9a67-4c79-83f6-47e3c5ad40cf> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
