# Build a Rail-Crossing Safety Sandbox

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-rail-crossing-safety-sandbox](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Rail-Crossing Safety Sandbox](https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude vision and Python to simulate rail-crossing safety decisions.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. Five deterministic replays, a naive-vs-safe planner report (Markdown, HTML, SVG), and the speed × deceleration sweep all run, with 5 tests passing. The Claude vision step is replaced by hand-labelled scene facts.

## Overview

This is a small, deterministic safety simulation. Each fictional scene (late signal activation, blocked exit, low-confidence weather, and two labelled reconstructions) is replayed through a naive planner and a safety-first planner. The report shows where the naive planner ends up stopped inside the protected zone over the tracks.

**The guide's goals:**

- Five deterministic replays that let you rerun late activation, traffic blockage, low-confidence weather, and two labelled reconstruction patterns without paying for another image request.
- A side-by-side safety report that reveals the naive planner's protected-zone stop. Its Markdown, HTML, and SVG views let you compare both scores and trajectories.
- Secret Mission: A speed-by-deceleration sweep that shows where the planner switches between STOP and CLEAR.

## Skills & tools

Python, Safety-case thinking, Simulation, SVG/HTML reports, pytest

## What I built

- `sandbox.py`: the scenes, stopping-distance physics, both planners, scoring, the report writer (`report.md`, `report.html`, `report.svg`), and the sweep.
- `docs/report.*`: the generated reports.
- `test_sandbox.py`: determinism, the naive planner's in-zone stop, the safe planner never scoring lower, blocked-exit handling, and the STOP/CLEAR switch in the sweep.

## Steps (following the NextWork guide)

1. Set Up the Sandbox and Claude API
2. Make the Naive Rule Fail
3. Turn a Dashcam Still into Structured Perception
4. Build the Commit-Aware Safety Planner
5. Generate the Visual Safety Report

## How to run

```bash
pip install pytest
python sandbox.py    # writes report.md / .html / .svg
pytest -q
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox/blob/main/docs/verification.txt).

```bash
python3 sandbox.py && mkdir -p docs && cp report.md report.html report.svg docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider
```

## What isn't done, and why

The guide sends crossing images to Claude's vision API (a paid API key) to extract scene facts. I don't use a paid API, so each scene's facts are labelled by hand in `sandbox.py`. Everything downstream (planners, scoring, reports, sweep) is the same deterministic logic.

---

Original project: <https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox/blob/main/docs/verification.txt):

```text
$ python3 sandbox.py && mkdir -p docs && cp report.md report.html report.svg docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider

# Rail-crossing safety report (fictional sandbox)

| Scene | Naive | Score | Safe | Score |
|---|---|---|---|---|
| late_activation | CLEAR | 70 | CLEAR | 70 |
| traffic_blockage | CLEAR (in zone!) | 0 | STOP | 100 |
| low_confidence_weather | CLEAR | 40 | STOP | 100 |
| reconstruction_A | STOP | 100 | STOP | 100 |
| reconstruction_B | STOP (in zone!) | 0 | CLEAR | 70 |

Naive total: 210 / Safe total: 440

## Speed x deceleration sweep (active signal, 30 m from the line)

| km/h | 2.0 m/s2 | 3.0 m/s2 | 4.0 m/s2 | 5.0 m/s2 | 6.0 m/s2 |
|---|---|---|---|---|---|
| 20 | STOP | STOP | STOP | STOP | STOP |
| 30 | STOP | STOP | STOP | STOP | STOP |
| 40 | CLEAR | STOP | STOP | STOP | STOP |
| 50 | CLEAR | CLEAR | CLEAR | STOP | STOP |
| 60 | CLEAR | CLEAR | CLEAR | CLEAR | CLEAR |
| 70 | CLEAR | CLEAR | CLEAR | CLEAR | CLEAR |
| 80 | CLEAR | CLEAR | CLEAR | CLEAR | CLEAR |
| 90 | CLEAR | CLEAR | CLEAR | CLEAR | CLEAR |
| 100 | CLEAR | CLEAR | CLEAR | CLEAR | CLEAR |

.....                                                                    [100%]
5 passed in 0.01s

[exit code 0]
```

