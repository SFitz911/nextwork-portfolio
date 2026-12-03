# Build a Smart Google Sheet with Gemini

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-smart-google-sheet-with-gemini](https://github.com/SFitz911/nextwork-build-a-smart-google-sheet-with-gemini) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/31376ca6-977d-4bd9-8e94-2891ff503777) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Smart Google Sheet with Gemini](https://nextwork.ai/projects/31376ca6-977d-4bd9-8e94-2891ff503777) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Clean, analyze, and report sales data with Gemini in Google Sheets.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 📝 Documented only. This project needs a Google account with Gemini; a Google Workspace account (Gmail, Calendar, Docs, Sheets), which I can't use or create from this setup.

## Overview

Clean, analyze, and report sales data with Gemini in Google Sheets. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A clean sales tab with 190 orders and a Sales column.
- An AI-filled Category column made with one formula.
- An Analysis tab with three charts and a Summary tab of the trends.
- Secret Mission: Add a new month of sales and refresh the whole sheet.
- Google AI Pro or Ultra, or a Business or Enterprise Workspace plan. Free limits run out partway through.
- Google Sheets with your Google Account set to US English.
- No code, terminal, or AI experience needed.

## Skills & tools

Google Sheets, Gemini, Data cleaning, Reporting

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Open Your Sales Sheet and Gemini
2. Clean the Sales Data
3. Categorize Products with AI
4. Analyze Sales Trends
5. Create a Team Summary

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-smart-google-sheet-with-gemini/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/31376ca6-977d-4bd9-8e94-2891ff503777>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Open Your Sales Sheet and Gemini

- [ ] Create a blank Google Sheet for the sample data.
- [ ] Import the messy sales data as Smart Sales Sheet.
- [ ] Check that Gemini's reply names the 10 duplicate rows.
- [ ] Download messy-sales.xlsx from the sample repository.
- [ ] Open Google Sheets .
- [ ] Sign in with the Google Account linked to your eligible plan, if asked.
- [ ] Select Blank spreadsheet.
- [ ] Select File in the top menu.

### Step 2: Clean the Sales Data

- [ ] Get a cleanup plan from Gemini for every data problem.
- [ ] Review and approve the plan.
- [ ] Verify 190 orders and a $26,261 total.
- [ ] Copy this prompt, which asks Gemini to plan every fix before it changes anything:
- [ ] The request groups every cleanup rule into one reviewed action.
- [ ] The matching-product rule gives Gemini a basis for filling each blank Unit Price value.
- [ ] The final rule defines Sales as Quantity multiplied by Unit Price.
- [ ] The last sentence requires a plan before any changes are applied.

### Step 3: Categorize Products with AI

- [ ] Write an AI formula that categorizes the first product.
- [ ] Generate all 190 categories in column H.
- [ ] Verify a category for each type of product.
- [ ] Select cell H1.
- [ ] Type Category.
- [ ] Select cell H2.
- [ ] Paste this formula, which asks AI to label the product in C2:
- [ ] The prompt limits the result to Accessory, Display, or Audio.

### Step 4: Analyze Sales Trends

- [ ] Build an Analysis tab with three summary tables and three charts.
- [ ] Add a note naming the fastest-growing region.
- [ ] Verify that June leads monthly sales at $5,491.
- [ ] Select cell A1 on the Sales tab.
- [ ] Return to the Ask Gemini side panel on the right.
- [ ] Send this prompt to build the Analysis tab:
- [ ] The first sentence asks Gemini to group sales by three business dimensions.
- [ ] The second sentence assigns a chart type to each requested comparison.

### Step 5: Create a Team Summary

- [ ] Create a Summary tab with five lines.
- [ ] Check that each line matches Analysis.
- [ ] Rewrite at least one line so it sounds like you.
- [ ] Switch back to the Ask Gemini side panel from earlier.
- [ ] Select the prompt field at the bottom of the panel.
- [ ] Generate the team summary by sending this exact prompt:
- [ ] The prompt uses Analysis as the source for the summary.
- [ ] The five named topics give each line a clear purpose.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. Gemini in Sheets also needs a Workspace plan with Gemini.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/31376ca6-977d-4bd9-8e94-2891ff503777> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
