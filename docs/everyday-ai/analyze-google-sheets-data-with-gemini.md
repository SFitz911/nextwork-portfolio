# Analyze Google Sheets Data with Gemini

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-analyze-google-sheets-data-with-gemini](https://github.com/SFitz911/nextwork-analyze-google-sheets-data-with-gemini) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/e67a6cd1-ed6d-444e-9f72-d6e7a7ca4998) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Analyze Google Sheets Data with Gemini](https://nextwork.ai/projects/e67a6cd1-ed6d-444e-9f72-d6e7a7ca4998) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Clean, analyze, and chart sales data in Google Sheets with free Gemini.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 📝 Documented only. This project needs a Google account with Gemini; a Google Workspace account (Gmail, Calendar, Docs, Sheets), which I can't use or create from this setup.

## Overview

Clean, analyze, and chart sales data in Google Sheets with free Gemini. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A Clean tab of 190 orders with no duplicates, one name per product, and real dates, plus a Sales column that adds up.
- Formula checks that prove Gemini's answers.
- A monthly sales chart you can filter by region.
- Secret Mission: The same check-first workflow on a spreadsheet of your own.
- following Part 1 .
- A Google Account for Google Sheets and the Gemini app .
- No Google AI plan. The free Gemini app works.
- No code, terminal, or AI experience needed.

## Skills & tools

Google Sheets, Gemini, Charts

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Import the Messy Sales Data
2. Clean Data with Gemini
3. Verify Answers with Formulas
4. Create a Filterable Sales Chart
5. Write a Shareable Summary

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-analyze-google-sheets-data-with-gemini/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/e67a6cd1-ed6d-444e-9f72-d6e7a7ca4998>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Import the Messy Sales Data

- [ ] Download the messy-sales.xlsx Excel file.
- [ ] Import it into a spreadsheet named Sales Analysis.
- [ ] Spot the problems in its 200 orders.
- [ ] Download the Excel file .
- [ ] Go to Google Sheets .
- [ ] Sign in to your Google Account, if asked.
- [ ] Select Blank spreadsheet.
- [ ] Select File in the top menu.

### Step 2: Clean Data with Gemini

- [ ] Share the messy sales data with Gemini.
- [ ] Get an audit and a cleaned table from Gemini.
- [ ] Paste 190 cleaned orders into a Clean tab.
- [ ] Select the Sales tab.
- [ ] Select File in the top menu.
- [ ] Select Download.
- [ ] Select Comma Separated Values (.csv).
- [ ] Start a new chat at gemini.google.com .

### Step 3: Verify Answers with Formulas

- [ ] Ask Gemini for answers with formula checks.
- [ ] Place the formulas beside the cleaned data.
- [ ] Match every result with the known figures.
- [ ] Ask Gemini for three answers, each with a formula you can check, by sending this prompt in the same chat:
- [ ] The three questions establish the claims you need to test.
- [ ] The SUMIFS formulas check results against matching rows.
- [ ] The QUERY formula creates a product ranking from the cleaned table.
- [ ] Switch back to Sales Analysis.

### Step 4: Create a Filterable Sales Chart

- [ ] Get chart guidance from Gemini.
- [ ] Build a monthly line chart from a pivot table.
- [ ] Filter the chart to West with a Region slicer.
- [ ] Switch back to the same Gemini chat.
- [ ] Paste this prompt into the Ask Gemini box:
- [ ] tab named Clean, with headers in row 1 tells Gemini where the data lives.
- [ ] Which chart type fits monthly sales best asks it to match the chart to monthly data.
- [ ] click-by-click steps asks for a pivot table, a line chart, and a Region slicer you can follow.

### Step 5: Write a Shareable Summary

- [ ] Ask Gemini for exactly five plain-English findings.
- [ ] Create a Summary tab containing the five findings.
- [ ] Check every finding against your formulas and chart.
- [ ] Switch back to the same Gemini chat.
- [ ] Paste this prompt into the Ask Gemini box:
- [ ] The five requested topics give each line one clear job.
- [ ] Plain English keeps the findings understandable outside the spreadsheet.
- [ ] Press Enter.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/e67a6cd1-ed6d-444e-9f72-d6e7a7ca4998> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
