# Automate Your Calendar with AI

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-automate-your-calendar-with-ai](https://github.com/SFitz911/nextwork-automate-your-calendar-with-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/6ac4b62d-0558-51eb-a3cc-89522aa5cf45) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automate Your Calendar with AI](https://nextwork.ai/projects/6ac4b62d-0558-51eb-a3cc-89522aa5cf45) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build an AI workflow in n8n that uses ChatGPT to manage your Google Calendar.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 📝 Documented only. This project needs an n8n account wired to Google OAuth; a signed-in ChatGPT account; a Google Workspace account (Gmail, Calendar, Docs, Sheets), which I can't use or create from this setup.

## Overview

Build an AI workflow in n8n that uses ChatGPT to manage your Google Calendar. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🔧 Set up an AI workflow using n8n.
- 🤖 Integrate ChatGPT and Google Calendar into your workflow.
- ⚙️ Configure dynamic expressions and a system message for accurate scheduling.
- 💎 Secret Mission: Customize your AI assistant's personality with prompt engineering.

## Skills & tools

n8n, OpenAI API, Google Calendar, Workflow automation

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Sign up for n8n
2. Start a new workflow
3. Integrate AI into Your Workflow
4. Connect to Google Calendar
5. Write a System Message
6. Test Your Workflow

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-automate-your-calendar-with-ai/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/6ac4b62d-0558-51eb-a3cc-89522aa5cf45>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Sign up for n8n

- [ ] Sign up to n8n (for free)
- [ ] Explore the n8n workspace
- [ ] Head to the n8n website.
- [ ] Select Get started for free.
- [ ] Enter your email address into the Company Email section.
- [ ] Select Sign in from the top of the page.
- [ ] Enter your n8n account name and select Sign in.
- [ ] Enter your Email and Password, then select Sign in.

### Step 2: Start a new workflow

- [ ] Create a new workflow in n8n
- [ ] Add a chat trigger to the workflow
- [ ] Test the chat trigger
- [ ] Back in your n8n workspace, select Start from scratch.
- [ ] Using image recognition to sort and categorize photos you upload to a folder.
- [ ] Using generative AI to automatically draft a reply to new emails in your inbox.
- [ ] Let's start by selecting Add first step in the middle of your canvas.
- [ ] Here, you're asked for your workflow's trigger.

### Step 3: Integrate AI into Your Workflow

- [ ] Add an AI Agent node to your workflow.
- [ ] Connect an OpenAI Chat Model.
- [ ] Select the + button to add a new node.
- [ ] From the list of options, select AI.
- [ ] Select AI Agent.
- [ ] The left hand side represents the inputs i.e. the chat messages you send that trigger your workflow.
- [ ] The middle section represents the AI agent's setup.
- [ ] The right hand side represents the outputs i.e. the actions or results your agent will deliver.

### Step 4: Connect to Google Calendar

- [ ] Add a connection to Google Calendar.
- [ ] Set up dynamic expressions for event scheduling.
- [ ] Select the + button for your AI Agent's Tool.
- [ ] Search for Google Calendar and select it. We're going to use it to create new events in your calendar!
- [ ] Under Credential to connect with, select + Create new credential.
- [ ] Select Sign in with Google.
- [ ] Select the account that's connected to a Google Calendar you use.
- [ ] Make sure all access permissions are checked, then select Continue.

### Step 5: Write a System Message

- [ ] Add a system message to your AI agent.
- [ ] Configure the system message to use Expression mode.
- [ ] In your n8n workflow's canvas, double click on your AI Agent.
- [ ] Select Add Option at the bottom of the screen.
- [ ] Select System Message.
- [ ] Before you start typing, switch the System Message setting from Fixed to Expression.
- [ ] Enter a system message that tells your AI Agent what it's meant to do, and information on today's date.
- [ ] Check: Make sure to replace the TIMEZONE placeholder in the last line of the System Message with your local time zone.

### Step 6: Test Your Workflow

- [ ] Test your AI workflow with a chat message.
- [ ] Verify the calendar event was created at the correct time.
- [ ] Close any open setup panels so you're back on your canvas.
- [ ] Click into your chat's message box.
- [ ] Start the conversation with Hello to confirm your chat model is working.
- [ ] Check that your system message uses straight quotes (') and not curly quotes (' or ') in the .setZone() and .toFormat() functions.
- [ ] Now try to book a time in your own calendar.
- [ ] Open your Google Calendar.

### Step 7: Secret mission

- [ ] Change how your calendar assistant talks and books meetings.
- [ ] Showcase advanced prompt engineering skills in your documentation!

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The workflow needs OAuth access to a real Google Calendar and an OpenAI API key, which costs money.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/6ac4b62d-0558-51eb-a3cc-89522aa5cf45> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
