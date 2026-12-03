# Build a Rocket Money Clone (broke)

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-rocket-money-clone-broke](https://github.com/SFitz911/nextwork-build-a-rocket-money-clone-broke) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/774de76c-34c1-49fe-a8e4-951b4dd6ee62) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Rocket Money Clone (broke)](https://nextwork.ai/projects/774de76c-34c1-49fe-a8e4-951b4dd6ee62) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Run broke locally, build a budget, and ask AI for private money insights.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs an OpenRouter API key; my personal data, which I can't use or create from this setup.

## Overview

Run broke locally, build a budget, and ask AI for private money insights. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- Your own local money dashboard that you can stop from Terminal or PowerShell. You can restart it whenever you want to inspect your money.
- An AI-assisted money check-in where you can ask questions through OpenRouter. The panel confirms that it Sees a summary of your money.
- Secret Mission: Replace the CSV dataset with a Plaid Sandbox test bank. You will reveal linked-bank features such as upcoming bills.

## Skills & tools

Personal finance apps, OpenRouter, Plaid Sandbox

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Install and Start broke
2. Connect Your Private Database
3. Sign In and Inspect the Empty App
4. Import Transactions and Build a Budget
5. Connect AI to Your Money Summary

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-rocket-money-clone-broke/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/774de76c-34c1-49fe-a8e4-951b4dd6ee62>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Install and Start broke

- [ ] Confirm that Node.js version 22.18 or newer is available.
- [ ] Confirm that Git is available in Terminal or PowerShell.
- [ ] Install broke so its setup page runs locally.
- [ ] Press Cmd+Space to open macOS search.
- [ ] Type Terminal into the search bar.
- [ ] Press Enter to open Terminal.
- [ ] Check your installed Node.js version by running this command:
- [ ] Press the Windows key to open Windows search.

### Step 2: Connect Your Private Database

- [ ] Create a free Supabase project with the default Data API settings.
- [ ] Connect broke with the Project URL plus both project keys.
- [ ] Turn on broke's tables through the Session pooler.
- [ ] Switch back to the broke setup page in your browser.
- [ ] Follow the Supabase link in the Create your free database card.
- [ ] Create a free Supabase account using your preferred sign-in method if the sign-up page appears.
- [ ] Start a new project on the Free plan.
- [ ] Enter any project name in the project name field.

### Step 3: Sign In and Inspect the Empty App

- [ ] Set the Supabase Site URL to your current broke localhost address.
- [ ] Complete the email sign-in flow in the same browser.
- [ ] Reach the dashboard without adding money data so you can inspect its empty state.
- [ ] On the broke sign-in page, find the One step before your first sign-in prompt.
- [ ] Record the localhost address shown in the prompt here: your broke localhost address.
- [ ] Click the link in the prompt to open Supabase URL Configuration.
- [ ] Paste your broke localhost address into the Site URL field.
- [ ] Click Save.

### Step 4: Import Transactions and Build a Budget

- [ ] Import the supplied bank statement into a new account.
- [ ] Confirm the imported money picture on the dashboard.
- [ ] Accept the suggested monthly budget.
- [ ] Select Accounts in broke's left sidebar, then Add account.
- [ ] Scroll past the bank options to the other ways to add an account.
- [ ] Select Import a statement.
- [ ] Choose broke-sample-statement.csv in the file picker.
- [ ] Check that Date is already mapped to Date.

### Step 5: Connect AI to Your Money Summary

- [ ] Connect OpenRouter with Free models selected.
- [ ] Approve the connection after checking its localhost address.
- [ ] Ask broke AI about your imported money summary.
- [ ] Select More in broke's left sidebar, then Connect your AI.
- [ ] Find the OpenRouter card at the top of the page.
- [ ] Read the note under the button. Free models only get a summary of your money.
- [ ] Select Connect OpenRouter.
- [ ] Complete the free OpenRouter account flow if prompted.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It works on my own personal data and accounts, which I keep out of a public learning portfolio. The AI panel sends money summaries to an outside model API.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/774de76c-34c1-49fe-a8e4-951b4dd6ee62> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
