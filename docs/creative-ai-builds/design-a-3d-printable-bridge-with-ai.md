# Design a 3D-Printable Bridge with AI

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-design-a-3d-printable-bridge-with-ai](https://github.com/SFitz911/nextwork-design-a-3d-printable-bridge-with-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Design a 3D-Printable Bridge with AI](https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude and CAD tools to design and slice a modular truss bridge.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs a signed-in Claude.ai / Claude Desktop account; CAD and slicer desktop apps, which I can't use or create from this setup.

## Overview

Use Claude and CAD tools to design and slice a modular truss bridge. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A one-piece bridge concept that makes the 609.6 mm span visibly too large for the target printer plate.
- A modular bridge assembly you can preview as five connected bays and export as flat-printing panels, crossbeams, and a fit-clearance coupon.
- A pass/fail constraint report covering part fit, total filament mass, and estimated print time while keeping the 100-pound target explicitly unverified.
- Secret Mission: Compare a coarser slicing preset and measure whether it cuts estimated print time by at least 10% without breaking the mass or build-volume limits.

## Skills & tools

CAD, 3D printing, Slicing, Constraint checking

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Your Mac Design Lab
2. Create the One-Piece Bridge Concept
3. Expose the Build-Volume Failure
4. Create Printable Bridge Parts
5. Audit the Manufacturing Constraints

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-design-a-3d-printable-bridge-with-ai/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Your Mac Design Lab

- [ ] Verify the system requirements for your Mac.
- [ ] Authenticate Claude Code 2.1.318 in Terminal.
- [ ] Prove OpenSCAD 2021.01 can preview a 20 mm cube.
- [ ] Click the Apple menu in the upper-left corner of your screen.
- [ ] Choose About This Mac.
- [ ] Confirm the displayed macOS version is 13.0 or later.
- [ ] Confirm your account provides Claude Pro, Max, Ultra, Team, Enterprise, Console, or supported-provider access.
- [ ] Press Cmd+Space to open Spotlight.

### Step 2: Create the One-Piece Bridge Concept

- [ ] Create a home-folder workspace containing the exact design brief.
- [ ] Have Claude justify a structural form before drawing it.
- [ ] Export the completed one-piece model as an STL file.
- [ ] Switch to Finder from the Dock.
- [ ] Select the home folder named with your macOS username in Finder's sidebar.
- [ ] Use Finder's folder creation control to create a new folder.
- [ ] Name the folder claude-bridge.
- [ ] Use Finder's contextual action for claude-bridge to open a Terminal window at that folder.

### Step 3: Expose the Build-Volume Failure

- [ ] Prepare Bambu Studio 2.9.1 with the Bambu Lab A1 mini profile.
- [ ] Test concept.stl on the virtual printer plate.
- [ ] Record the plate result in a screenshot plus the design brief.
- [ ] Choose the tab that matches the Bambu Studio installation on your Mac.
- [ ] Keep your installed copy if its version is 2.9.1.
- [ ] Press Cmd+Space to open Spotlight.
- [ ] Type Bambu Studio into Spotlight.
- [ ] Press Enter to open Bambu Studio.

### Step 4: Create Printable Bridge Parts

- [ ] Create the segmented bridge.scad revision.
- [ ] Preview the complete five-bay bridge assembly.
- [ ] Export five printable STL part types.
- [ ] Switch back to the signed-in Claude Code session in Terminal.
- [ ] Ask Claude to reread bridge-brief.md.
- [ ] Ask Claude to create bridge.scad as a five-panel modular revision.
- [ ] Require each panel to measure 121.92 mm along the span.
- [ ] Require the variables part, span, panel_count, panel_length, truss_height, truss_thickness, chord_width, member_width, bridge_width, crossbeam_size, tongue_depth, tongue_height, fit_clearance, plus $fn.

### Step 5: Audit the Manufacturing Constraints

- [ ] Assemble the complete bridge candidate across multiple plates.
- [ ] Slice every plate with the baseline manufacturing setup.
- [ ] Produce an evidence-based constraint report.
- [ ] Switch back to Bambu Studio from earlier.
- [ ] Click New Project.
- [ ] Import start_panel.stl twice with Add in the top toolbar.
- [ ] Import middle_panel.stl six times with Add in the top toolbar.
- [ ] Import end_panel.stl twice with Add in the top toolbar.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. The CAD and slicing tools are desktop GUI apps.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
