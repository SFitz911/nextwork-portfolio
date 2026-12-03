# Audit Family Photo Privacy

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-audit-family-photo-privacy](https://github.com/SFitz911/nextwork-audit-family-photo-privacy) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/0eec1df4-8bb6-4290-ae5b-5cef32155781) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Audit Family Photo Privacy](https://nextwork.ai/projects/0eec1df4-8bb6-4290-ae5b-5cef32155781) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude Code to audit old devices and app access to family photos.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs my personal data; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Use Claude Code to audit old devices and app access to family photos. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A redacted device inventory that lets you review every device signed in to the owner's Apple Account through neutral aliases.
- A permission review that surfaces apps with the broadest Photos access or Always location access. Available App Privacy Report domains provide context for apps already flagged.
- A read-only recommendation table that labels each item Keep, Reduce, Remove, or Verify Manually. Every recommendation includes a confidence label for the owner to review.
- Secret Mission: Add a transparent triage score that separates strong evidence from owner memory and unresolved questions.

## Skills & tools

Privacy auditing, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up a Private Audit Workspace
2. Check App Privacy Report Status
3. Build a Redacted Access Inventory
4. Generate Read-Only Recommendations
5. Apply Approved Fixes and Recount

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-audit-family-photo-privacy/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/0eec1df4-8bb6-4290-ae5b-5cef32155781>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up a Private Audit Workspace

- [ ] Confirm that the Mac and iPhone meet the audit requirements.
- [ ] Authenticate a verified Claude Code installation with eligible paid access.
- [ ] Create the only redacted file intended for Claude Code to inspect.
- [ ] Click the Apple menu in the top-left corner of the Mac screen.
- [ ] Select About This Mac.
- [ ] Confirm that the Mac runs macOS 13.0 or later.
- [ ] Confirm that the Mac has at least 4 GB of memory.
- [ ] On the iPhone, open Settings.

### Step 2: Check App Privacy Report Status

- [ ] Check the current App Privacy Report state.
- [ ] Inspect available behavior evidence without retaining sensitive details.
- [ ] Record the report status and its role in the audit.
- [ ] Open Settings on the iPhone.
- [ ] Tap Privacy & Security.
- [ ] Tap App Privacy Report.
- [ ] Ask the owner to approve activation if Turn on App Privacy Report is displayed.
- [ ] Tap Turn on App Privacy Report after the owner approves.

### Step 3: Build a Redacted Access Inventory

- [ ] Inventory every signed-in device with a neutral alias.
- [ ] Inventory broad Photos access plus Location Services access set to Always.
- [ ] Attach limited domain context before recording baseline counts.
- [ ] Return to the Settings app on the owner's iPhone.
- [ ] Tap the owner's name at the top of Settings.
- [ ] Scroll through the complete device list from the first entry to the last.
- [ ] Keep each device entry closed to avoid exposing details that this audit does not need.
- [ ] Switch back to audit-notes.txt in TextEdit.

### Step 4: Generate Read-Only Recommendations

- [ ] Set Terminal's working directory to family-photo-audit.
- [ ] Generate a confidence-labeled recommendation table in restricted mode.
- [ ] Record only the recommendation labels accepted by the owner.
- [ ] Return to the Terminal window from the setup step.
- [ ] Type cd followed by one space.
- [ ] In Finder, select Documents in the sidebar.
- [ ] Drag family-photo-audit from Finder into Terminal.
- [ ] Press Return in Terminal.

### Step 5: Apply Approved Fixes and Recount

- [ ] Review connected devices with the owner.
- [ ] Reduce selected Photos access and Location Services access.
- [ ] Recount every category from the baseline.
- [ ] Switch back to Settings on the iPhone.
- [ ] Tap Privacy & Security.
- [ ] Tap Safety Check.
- [ ] Tap Manage Sharing & Access.
- [ ] Review the connected devices with the owner.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It works on my own personal data and accounts, which I keep out of a public learning portfolio. It audits my own old devices and app access to family photos.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/0eec1df4-8bb6-4290-ae5b-5cef32155781> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
