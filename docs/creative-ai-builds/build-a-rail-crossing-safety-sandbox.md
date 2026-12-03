# Build a Rail-Crossing Safety Sandbox

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-build-a-rail-crossing-safety-sandbox](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Rail-Crossing Safety Sandbox](https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude vision and Python to simulate rail-crossing safety decisions.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** ✅ Completed. Five deterministic replays, a naive-vs-safe planner report (Markdown, HTML, SVG), and the speed × deceleration sweep (secret mission: the commit boundary) all run. The vision step now runs on a real vision model: two dashcam stills become validated 7-field Perception objects, which feed the same planners. The model is a local open model (qwen2.5vl:3b through Ollama) standing in for Claude Haiku, and its answers are cached so replays never repeat an image request. 8 tests pass.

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
- `vision.py`: the guide's adapter (image → validated `Perception`), with the same prompt plus the Perception JSON schema as structured output. It calls a local vision model, and anything outside the contract is rejected.
- `make_frames.py`: draws two fictional dashcam stills (gates down + lamps lit + train approaching; gates up + clear), so no real footage or licensing is involved.
- `perceive_and_plan.py` + `docs/vision-replay.md`: cached perception → Scene → naive and safe planners, with the model's fields shown against my hand labels. The 3B model got 6 of 8 fields right: it missed the train and saw dark lamps as lit. The planner only reads typed fields, so both errors are visible.
- `perceptions/*.json`: the saved model answers that the replay reuses. `test_vision.py` proves the contract rejects bad values, the fields map onto the planner, and the replay never calls the model.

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
python3 sandbox.py && mkdir -p docs && cp report.md report.html report.svg docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider && /workspace/nextwork-portfolio/.venv/bin/python make_frames.py && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_vision.py && /workspace/nextwork-portfolio/.venv/bin/python perceive_and_plan.py | grep -q 'Perception errors'
```

## Notes

**Model substitution:** the guide sends the image to Claude Haiku with Pydantic structured output. I don't have an Anthropic API key, so the same prompt and schema go to qwen2.5vl:3b running locally in Ollama. I added three sentences to the prompt about the dashcam viewpoint and what the lamp, train, and clearance fields mean. Without them, the 3B model put the camera car "on_tracks" in both frames.

---

Original project: <https://nextwork.ai/projects/512ec31c-f113-4a33-ac8b-0fbce928bdae> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox/blob/main/docs/verification.txt):

```text
$ python3 sandbox.py && mkdir -p docs && cp report.md report.html report.svg docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider && /workspace/nextwork-portfolio/.venv/bin/python make_frames.py && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_vision.py && /workspace/nextwork-portfolio/.venv/bin/python perceive_and_plan.py | grep -q 'Perception errors'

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

........                                                                 [100%]
8 passed in 0.05s
wrote frames/active.png frames/clear.png
...                                                                      [100%]
3 passed in 0.02s

[exit code 0]
```

