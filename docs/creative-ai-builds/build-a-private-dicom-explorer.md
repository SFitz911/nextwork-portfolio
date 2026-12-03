# Build a Private DICOM Explorer

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-a-private-dicom-explorer](https://github.com/SFitz911/nextwork-build-a-private-dicom-explorer) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Private DICOM Explorer](https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a local DICOM viewer with MPR, 3D views, and a privacy-aware audit.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a local DICOM viewer with MPR, 3D views, and a privacy-aware audit. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A private local viewer where a browser-selected DICOM folder fills axial, sagittal, coronal, plus experimental 3D panels.
- Practical inspection controls for scrolling slices, adjusting window and level, measuring distance, rotating the 3D view, plus switching rendering presets.
- A privacy-aware audit that checks a separate best-effort header-scrubbed copy without printing the identifier values it compares.
- Secret Mission: Prove that Claude Code cannot read the protected scan folders while Safari still displays the same local series.

## Skills & tools

DICOM, Medical imaging (MPR, 3D), Privacy auditing, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up a Privacy-First Workspace
2. Render the First Local Slice
3. Build MPR and Experimental 3D
4. Add Inspection Tools and Safe Statistics
5. Create and Audit a Scrubbed Copy

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-a-private-dicom-explorer/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up a Privacy-First Workspace

- [ ] Install or verify the required macOS tools.
- [ ] Create separate folders for the project and medical files.
- [ ] Start Claude Code with the privacy permissions active.
- [ ] Press Cmd+Space to open macOS search.
- [ ] Type Terminal in the search bar.
- [ ] Press Enter to open Terminal.
- [ ] Check the installed Node.js version by running this command:
- [ ] Download the official node-v26.13.0.pkg installer.

### Step 2: Render the First Local Slice

- [ ] Create the dark viewer shell with a browser-controlled folder picker.
- [ ] Install the pinned browser imaging dependencies.
- [ ] Render the first compatible local slice in Safari.
- [ ] Use private-dicom-explorer as the private package name.
- [ ] Use 8.3.5 for vite.
- [ ] Use 5.15.2 for @cornerstonejs/core.
- [ ] Use 5.15.2 for @cornerstonejs/dicom-image-loader.
- [ ] Use 5.15.2 for @cornerstonejs/tools.

### Step 3: Build MPR and Experimental 3D

- [ ] Replace the temporary stack preview with the local-series loader.
- [ ] Preload compatible slices before creating the shared volume.
- [ ] Render axial, sagittal, coronal, and experimental 3D views in Safari.
- [ ] The loader parses selected files locally through parseCandidate().
- [ ] Each group matches the series UID, frame of reference UID, orientation, rows, and columns.
- [ ] Multi-frame objects are excluded from this experimental path.
- [ ] The largest compatible multi-slice group is selected.
- [ ] Instances are sorted by instance number before their image IDs are created.

### Step 4: Add Inspection Tools and Safe Statistics

- [ ] Assign inspection tools to the MPR viewports.
- [ ] Connect the ruler controls and 3D presets.
- [ ] Display a non-identifying scan summary.
- [ ] In src/main.js, replace the existing import section with this completed section:
- [ ] The tools package provides windowing, measurement, scrolling, rotation, and tool-group management.
- [ ] The CONSTANTS export provides the available 3D rendering presets.
- [ ] The ToolEnums name keeps mouse bindings separate from the viewport enums stored in Enums.
- [ ] Find the top-level state declarations below the element references.

### Step 5: Create and Audit a Scrubbed Copy

- [ ] Create a separate header-scrubbed copy outside the project workspace.
- [ ] Audit selected identifier fields without printing their values.
- [ ] Load the scrubbed copy through Safari's folder picker.
- [ ] Press Cmd+Space to open macOS search.
- [ ] Type Terminal into the search bar.
- [ ] Press Enter to open a separate Terminal window.
- [ ] Move this Terminal to ~/Projects/private-dicom-explorer by running this command:
- [ ] Install deid at 0.4.13 with pydicom at 3.0.2 by running this command:

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The secret mission also relies on macOS/Safari folder permissions.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
