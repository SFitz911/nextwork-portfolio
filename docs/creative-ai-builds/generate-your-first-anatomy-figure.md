# Generate Your First Anatomy Figure

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-generate-your-first-anatomy-figure](https://github.com/SFitz911/nextwork-generate-your-first-anatomy-figure) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/fc800e5d-42ae-42cd-b1c5-0d1d875b6e0d) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Generate Your First Anatomy Figure](https://nextwork.ai/projects/fc800e5d-42ae-42cd-b1c5-0d1d875b6e0d) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Create and improve an interactive metronome with Anatomy and Claude Code.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The Anatomy skill was installed with the guide's `npx skills add wheresryan22/anatomy -g -a claude-code` (into an isolated Claude Code config). The real Claude Code CLI lists and launches `anatomy`, and the bundled dial-indicator reference was built and opened in headless Chrome. A local model could not generate the figure: the 7B coder was OOM-killed and the 3B looped into broken CSS. So the build agent wrote the standalone metronome page. In Chrome its pendulum swings at a measured 120 ticks/min, and dragging the weight up slowed both the readout and the measured swing (43 bpm). Review notes name the key simplification, a straight-line tempo scale. Secret mission: v2 computes tempo from a compound-pendulum model (the draft's "120" really swings at about 114) and E opens an exploded view. Partial because Claude Code + Anatomy didn't generate the figure and it isn't drawn with the skill's isometric kit.

## Overview

A moving figure can explain a mechanism faster than a paragraph, but only if its motion is true. This build makes a first-draft metronome, then audits it. The draft's straight-line tempo scale is the weak point, so the corrected version drives every number from a pendulum model and lets you take the mechanism apart.

**The guide's goals:**

- A repeatable Anatomy workflow that turns a precise prompt into a standalone HTML figure you can open in Google Chrome.
- Responsive metronome controls where dragging the sliding weight changes the pendulum motion or tempo readout.
- Review notes that identify the model's most important simplification. They also explain why motion communicates the mechanism more clearly than a paragraph.
- Secret Mission: Correct one simplification. Add an exploded view that reveals the pendulum, escapement, and spring housing.

## Skills & tools

Claude Code skills, Interactive SVG, Physics modelling, Browser testing (Playwright), Technical critique

## What I built

- `npx skills add wheresryan22/anatomy -g -a claude-code` installed the skill (into `~/.nw-anatomy/cc-home`, an isolated Claude Code config). `docs/skill-check.md`: the real Claude Code CLI's session lists `anatomy` among its skills, and the Skill tool returned "Launching skill: anatomy".
- Reference figure: `node examples/dial-indicator/build.mjs --light`, opened in headless Chrome with no console errors (`docs/reference-dial-indicator.png`).
- Generation attempt: the guide's `/anatomy` prompt went to local models (`tools/generate_draft.py`). qwen2.5-coder:7b was OOM-killed on this shared box. qwen2.5:3b produced 2,200 tokens of CSS that loops and never reaches a working page (`docs/local-model-draft-attempt.txt`), so it wasn't used.
- `metronome.html`, the first draft written by the build agent: a light-theme metronome on a wooden plinth in a card (Fig 1, title, hint, live readout), with a draggable sliding weight, arrow keys, an escape wheel that ticks once per swing, and reduced-motion support. `docs/check-v1.json` (`tools/check_figure.mjs`): no page errors, the pendulum moves, the start readout is 120 bpm and the measured swing is 120 ticks/min. After dragging the weight up 90 px, the readout is 43 bpm and the measured swing is 43 ticks/min (`docs/v1-start.png`, `docs/v1-after-drag.png`).
- `review-notes.md`: the guide's critique prompt answered by qwen2.5:3b (verbatim in `docs/review-raw-qwen2.5-3b.md`, with its two factual errors called out), then the reviewed critique. The most important assumption is the straight-line tempo-vs-position scale; the notes also cover constant amplitude, a decorative escapement, point masses and small angles, and why motion beats a paragraph.
- Secret mission, `v2/metronome.html`: `bpmAt(s)` is the compound-pendulum period (50 g bob 4 cm below the pivot, 10 g sliding weight, 12 g/m rod). The scale marks sit at the model's positions, and E eases the case front, pendulum, clockwork and plinth apart and back. `docs/check-v2.json`: 120 bpm at 9.9 cm, measured 120 ticks/min, drag to 47 bpm and measured 47 ticks/min. Exploded = 1.00, then reassembled = 0.00, and the draft's 120 position really runs at 113.9 bpm (`docs/v2-start.png`, `docs/v2-after-drag.png`, `docs/v2-exploded.png`).

## Steps (following the NextWork guide)

1. Set Up Your Mac
2. Install Anatomy and Explore a Reference Figure
3. Generate and Critique the Metronome

## How to run

```bash
npx skills add wheresryan22/anatomy -g -a claude-code
# open the pages directly in Chrome:  metronome.html  (draft)   v2/metronome.html  (corrected, press E)
NODE_PATH=<dir with playwright-core> node tools/check_figure.mjs $PWD/metronome.html $PWD/docs/v1 v1
NODE_PATH=<dir with playwright-core> node tools/check_figure.mjs $PWD/v2/metronome.html $PWD/docs/v2 v2
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-generate-your-first-anatomy-figure/blob/main/docs/verification.txt).

```bash
python3 -c "import json;a=json.load(open('docs/check-v1.json'));b=json.load(open('docs/check-v2.json'));assert not a['errors'] and not b['errors'] and a['pendulum_moving'] and b['pendulum_moving'];assert a['measured_ticks_per_min_start']==120 and b['measured_ticks_per_min_start']==120;assert a['measured_ticks_per_min_after_drag']<100 and b['measured_ticks_per_min_after_drag']<100;assert b['exploded']>0.99 and b['reassembled']<0.01;assert abs(b['model']['bpm_at_draft_120_position']-120)>3" && grep -q 'most important assumption' review-notes.md && grep -q 'compound pendulum' review-notes.md && grep -q 'Launching skill: anatomy' docs/skill-check.md && grep -q 'function bpmAt' v2/metronome.html && echo ANATOMY OK
```

## Notes

Anatomy's own build pipeline (isometric kit, audits, line checks) is aimed at a frontier model working for 30–90 minutes. The figure here is a hand-written front elevation in the same card format, not a kit-built isometric drawing.

## What isn't done, and why

Claude Code didn't drive the generation. There's no Claude account, and the box's local models can't run the Anatomy skill: the 7B coder was OOM-killed and the 3B output was broken. So the build agent wrote both metronome pages, and the figure isn't drawn with the skill's isometric kit. The critique's first draft came from a local model and was corrected by the build agent. Chrome checks ran headless on Linux (Playwright), not in Chrome on a Mac.

---

Original project: <https://nextwork.ai/projects/fc800e5d-42ae-42cd-b1c5-0d1d875b6e0d> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-generate-your-first-anatomy-figure/blob/main/docs/verification.txt):

```text
$ python3 -c "import json;a=json.load(open('docs/check-v1.json'));b=json.load(open('docs/check-v2.json'));assert not a['errors'] and not b['errors'] and a['pendulum_moving'] and b['pendulum_moving'];assert a['measured_ticks_per_min_start']==120 and b['measured_ticks_per_min_start']==120;assert a['measured_ticks_per_min_after_drag']<100 and b['measured_ticks_per_min_after_drag']<100;assert b['exploded']>0.99 and b['reassembled']<0.01;assert abs(b['model']['bpm_at_draft_120_position']-120)>3" && grep -q 'most important assumption' review-notes.md && grep -q 'compound pendulum' review-notes.md && grep -q 'Launching skill: anatomy' docs/skill-check.md && grep -q 'function bpmAt' v2/metronome.html && echo ANATOMY OK

ANATOMY OK

[exit code 0]
```

