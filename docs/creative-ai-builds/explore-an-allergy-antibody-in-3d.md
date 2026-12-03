# Explore an Allergy Antibody in 3D

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-explore-an-allergy-antibody-in-3d](https://github.com/SFitz911/nextwork-explore-an-allergy-antibody-in-3d) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Explore an Allergy Antibody in 3D](https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build an interactive 3D explainer of IgE allergy evidence with Claude Code.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build an interactive 3D explainer of IgE allergy evidence with Claude Code. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A four-stage allergy sequence you can play to see receptor-bound IgE progress from allergen cross-linking to a clearly labeled conceptual intervention.
- Two rotatable molecular views that let you distinguish red FcεRI alpha from blue IgE-Fc in 2Y7Q. You can also distinguish green Fab fragments from blue IgE-Fc in 5G64.
- An evidence-aware research story that traces generation, scoring, nomination, laboratory testing, and the experiments still needed.
- Secret Mission: Capture both deposited structures in focused screenshots and compare them in a short evidence audit.

## Skills & tools

Claude Code, Molecular visualization (PDB 2Y7Q, 5G64), Science communication

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up the Claude Code Project
2. Animate the Allergy Mechanism
3. Reveal the IgE-Receptor Contact in 3D
4. Add the Antibody Structure and Design Story
5. Test and Capture the Final Explainer

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-explore-an-allergy-antibody-in-3d/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up the Claude Code Project

- [ ] Create the allergy-antibody-explorer folder on your Desktop.
- [ ] Start a verified Claude Code session inside the project folder.
- [ ] Generate a linked three-file starter page that displays its heading in Chrome.
- [ ] Click Finder in the Dock to open a Finder window.
- [ ] Press Shift-Command-D to open the Desktop folder.
- [ ] Create a new folder by pressing Shift-Command-N.
- [ ] Type allergy-antibody-explorer and press Return.
- [ ] Press Cmd+Space to open Spotlight.

### Step 2: Animate the Allergy Mechanism

- [ ] Build a labeled mechanism scene with IgE, FcεRI, a food allergen, inflammatory mediators, plus a conceptual designed antibody.
- [ ] Animate four visual states with reduced-motion support.
- [ ] Verify that the sequence communicates the biology without presenting the conceptual intervention as clinical evidence.
- [ ] In the Claude Code session from earlier, ask Claude to add the complete mechanism panel inside index.html. Specify a mast-cell membrane, two FcεRI receptors, two IgE labels, a food allergen, inflammatory mediators, plus a conceptual designed antibody.
- [ ] Ask Claude to include four progress dots, a Play allergy sequence button, a Reset button, plus a short mechanism source note.
- [ ] Refresh the local index.html page in Chrome.
- [ ] Check that Claude placed the mechanism panel inside the page body in index.html.
- [ ] Confirm that the existing link to styles.css remains in the document head.

### Step 3: Reveal the IgE-Receptor Contact in 3D

- [ ] Test the evidence limit of the flat allergy animation.
- [ ] Resolve the evidence gap with a deposited molecular structure.
- [ ] Verify the receptor and IgE chain colors through interaction with the finished viewer.
- [ ] Switch back to the local page in Chrome.
- [ ] Refresh the page.
- [ ] Click Play allergy sequence.
- [ ] The deposited molecular evidence section contains the title Rotate the proteins and inspect the binding partners.
- [ ] The viewer uses the classes viewer_3Dmoljs molecule-viewer with data-pdb="2Y7Q".

### Step 4: Add the Antibody Structure and Design Story

- [ ] Add the deposited 5G64 structure with separate colors for IgE-Fc and Fab fragments.
- [ ] Present the computational generation process and laboratory results as a five-stage research loop.
- [ ] Add the remaining tests, source links, submission field, and scientific disclaimer.
- [ ] Switch back to the Claude Code session in your allergy-antibody-explorer folder.
- [ ] Ask Claude Code to append the final 5G64 structure card inside the existing .structure-grid. Specify a gray cartoon base style. Specify blue chains A and B. Specify green chains H, I, L, and M.
- [ ] Ask Claude Code to include the RCSB record link, the two-color legend, the touching-partners label, and the final green swatch style from the finished design.
- [ ] Refresh index.html in Chrome.
- [ ] Rotate the 5G64 structure with the primary mouse button.

### Step 5: Test and Capture the Final Explainer

- [ ] Review index.html, styles.css, and script.js for implementation issues.
- [ ] Test the finished explainer in Google Chrome and Safari.
- [ ] Complete the written and visual submission artifacts.
- [ ] Matching IDs connect the page controls to their script selectors.
- [ ] Accessible labels identify every interactive element.
- [ ] Every JavaScript declaration supports the finished page.
- [ ] Text contrast keeps each label readable.
- [ ] Responsive styles prevent small-screen overflow.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
