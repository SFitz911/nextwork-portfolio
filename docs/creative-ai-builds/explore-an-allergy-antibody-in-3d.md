# Explore an Allergy Antibody in 3D

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-explore-an-allergy-antibody-in-3d](https://github.com/SFitz911/nextwork-explore-an-allergy-antibody-in-3d) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Explore an Allergy Antibody in 3D](https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build an interactive 3D explainer of IgE allergy evidence with Claude Code.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The explainer is built and browser-tested. A four-stage sequence plays (receptor, IgE sensitization, allergen cross-linking and mediator release, then a clearly labelled conceptual intervention). Two rotatable 3Dmol.js viewers load the real deposited structures 2Y7Q (red FcεRIα, blue IgE-Fc) and 5G64 (blue IgE-Fc, green omalizumab-derived Fab). The secret mission's two-structure evidence audit, with captures, is written. The code follows the guide's full-code reference instead of being written live by Claude Code, and the Claude Code audit pass wasn't run.

## Overview

Allergy explainers often blur what is measured and what is hoped for. This page pairs a simple four-stage animation with two deposited RCSB PDB structures you can rotate, and labels the designed-antibody stage as conceptual.

**The guide's goals:**

- A four-stage allergy sequence you can play to see receptor-bound IgE progress from allergen cross-linking to a clearly labeled conceptual intervention.
- Two rotatable molecular views that let you distinguish red FcεRI alpha from blue IgE-Fc in 2Y7Q. You can also distinguish green Fab fragments from blue IgE-Fc in 5G64.
- An evidence-aware research story that traces generation, scoring, nomination, laboratory testing, and the experiments still needed.
- Secret Mission: Capture both deposited structures in focused screenshots and compare them in a short evidence audit.

## Skills & tools

3Dmol.js, Structural biology (PDB), HTML/CSS/JS, Playwright, Science communication

## What I built

- `index.html`, `styles.css`, `script.js`: the explainer. I added one fix: with the 3Dmol UI build the embedded `data-selectN`/`data-styleN` chain colors weren't applied (every chain rendered grey), so `script.js` re-applies the same attributes through the 3Dmol API once each structure loads.
- `check.mjs` + `serve_and_check.sh`: Playwright confirms the sequence passes through all four stages and ends on the "not proof" caption, both structures load with their chains (2Y7Q: A–D, 5G64: A–D, H, I, L, M) and colors, and the page throws no errors.
- `EVIDENCE-AUDIT.md` + `docs/structure-1.png`, `docs/structure-2.png` (secret mission): both binding complexes captured, plus three bullets separating direct structural evidence from the conceptual treatment.

## Steps (following the NextWork guide)

1. Set Up the Claude Code Project
2. Animate the Allergy Mechanism
3. Reveal the IgE-Receptor Contact in 3D
4. Add the Antibody Structure and Design Story
5. Test and Capture the Final Explainer

## How to run

```bash
python3 -m http.server 8777   # then open http://127.0.0.1:8777/
bash serve_and_check.sh       # browser check + screenshots (needs internet for 3Dmol.js and RCSB)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-explore-an-allergy-antibody-in-3d/blob/main/docs/verification.txt).

```bash
bash serve_and_check.sh | grep -q 'EXPLAINER OK' && test -s docs/structure-1.png && test -s docs/structure-2.png
```

## What isn't done, and why

The guide has Claude Code write the three files step by step and run a final audit of the code and claims. I used the guide's full-code reference and checked it with a browser test instead, because the local model can't drive a multi-step Claude Code build. That will be worth redoing when a capable model is available. I didn't test in Safari (Linux box), only Chrome.

---

Original project: <https://nextwork.ai/projects/aaaf288e-f500-4e59-91d8-23d711e3cc2c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-explore-an-allergy-antibody-in-3d/blob/main/docs/verification.txt):

```text
$ bash serve_and_check.sh | grep -q 'EXPLAINER OK' && test -s docs/structure-1.png && test -s docs/structure-2.png


[exit code 0]
```

