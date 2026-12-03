# Build an AI Tennis Coach

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-an-ai-tennis-coach](https://github.com/SFitz911/nextwork-build-an-ai-tennis-coach) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an AI Tennis Coach](https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Measure tennis strokes from phone video and create an AI coaching report.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The guide's pose pipeline (pinned mediapipe 1.2.2 + opencv 5.0.0.93, its overlay.py and coach.py unchanged) ran locally on freely licensed Wikimedia Commons footage, because nobody filmed their own strokes. The numbered overlay videos and per-stroke CSVs are real. The player-vs-pro comparison is reported as invalid: the only CC pro clip isn't side-on and has 3 usable rows. No cue was invented, and no practice retest was done. The local model's coaching draft failed review, so the report was written by hand. The secret mission was not done (no 10-rep footage).

## Overview

Phone video can't show racket speed or ball contact, but body landmarks can give repeatable proxies. This build runs the guide's analyzer on a CC-licensed coaching video, and shows how far those numbers can be trusted when the footage has cuts, close-ups and unknown slow motion.

**The guide's goals:**

- A set of numbered pose videos produced locally with MediaPipe plus OpenCV. You can play each clip to inspect full-body tracking through every stroke.
- Per-stroke CSV measurements where you can inspect wrist speed, body turn, knee bend, plus inferred contact position.
- A before-and-after coaching report from Claude Code with professional-reference differences, one priority cue, plus an immediate retest verdict.
- Secret Mission: Adapt the same pipeline to coach 10 repetitions of a golf swing, running stride, or basketball shot.

## Skills & tools

MediaPipe Pose Landmarker, OpenCV, uv, Signal peak detection, Data screening, Evidence-based reporting

## What I built

- `requirements.txt` (guide pins), `models/` (pose_landmarker_heavy, downloaded by the guide's curl; not committed: see run), `overlay.py` and `coach.py` from the guide, unchanged.
- `outputs/pose_check.mp4`: the guide's five-second skeleton check.
- `outputs/player_before_{forehand,backhand}_annotated.mp4` + `_metrics.csv` + `_summary.md`: 18 and 19 numbered strokes found by wrist-speed peaks. Contact sheets are in `docs/*_sheet.png`. Tracking holds on the wide shots and drops on the close-ups.
- `outputs/pro_rally_*`: the professional reference attempt (6 rows, 3 usable).
- `tools/screen_rows.py` → `outputs/*_screened.csv`, `outputs/screened_medians.md`: flags camera-cut and tracking artifacts (shoulder turn above 180°, or contact more than 4 shoulder-widths from the hip). This is my addition.
- `tools/local_coach.py` → `docs/local-model-report-attempt.md` (qwen2.5:3b on local Ollama, given coaching_prompt.md) and `docs/report-review.md` (5 errors found). The hand-written `outputs/coaching_report.md` concludes that no valid comparison and no cue are supported.
- `FOOTAGE.md`: sources and licences. `docs/retest-prompts.md`: the guide's retest prompts, not run.

## Steps (following the NextWork guide)

1. Set Up the Local Pose Lab
2. Film the Baseline and Reveal the Skeleton
3. Turn Repeated Strokes into Numbers
4. Compare with a Pro and Choose One Cue
5. Practise, Refilm, and Measure the Change

## How to run

```bash
uv venv --python 3.12 && uv pip install -r requirements.txt
mkdir -p models && curl -L https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/1/pose_landmarker_heavy.task -o models/pose_landmarker.task
uv run python overlay.py videos/baseline_forehand.mp4 --output outputs/pose_check.mp4 --seconds 5
uv run python coach.py videos/baseline_forehand.mp4 --label player_before_forehand --arm right --facing right
uv run python coach.py videos/baseline_backhand.mp4 --label player_before_backhand --arm right --facing right
uv run python coach.py videos/pro_rally.mp4 --label pro_rally --arm right --facing right --expected-strokes 8
python tools/screen_rows.py player_before_forehand player_before_backhand pro_rally
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-tennis-coach/blob/main/docs/verification.txt).

```bash
python3 -c "import csv;f=list(csv.DictReader(open('outputs/player_before_forehand_screened.csv')));b=list(csv.DictReader(open('outputs/player_before_backhand_screened.csv')));assert len(f)==18 and len(b)==19;assert sum(r['artifact']=='no' for r in f)==14;import os;assert all(os.path.getsize('outputs/'+x)>50000 for x in ['pose_check.mp4','player_before_forehand_annotated.mp4','player_before_backhand_annotated.mp4']);t=open('outputs/coaching_report.md').read();assert 'No cue is supported' in t and '101.4' in t;print('TENNIS OK')"
```

## Notes

Footage: EVD-tenis-003.ogv (User:Evdcoldeportes, CC BY-SA 2.5 CO) and 'Maria Sharapova on Amelia Island.ogv' (javajoba / Jack Kennard, CC BY 2.0), both from Wikimedia Commons. They were cut and re-encoded as shown in FOOTAGE.md, and the derived videos are under the same licences. The 30 MB pose model isn't committed; the run block downloads it.

## What isn't done, and why

No footage of the learner. A coaching-school demonstrator stands in for the player, and the clips include cuts and possibly slow motion. There's no side-on pro reference, so the player-vs-pro comparison and the one-cue output are reported as unsupported. No practice retest was done (the before-and-after goal is unmet). Claude Code was replaced by a local model whose report failed review, so the report was written by the build agent. The secret mission (10 reps of another movement) wasn't done: the freely licensed golf, squat and free-throw clips have only 1–2 reps.

---

Original project: <https://nextwork.ai/projects/f822c2ab-b535-4293-9fe7-fa982f46ed4f> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-tennis-coach/blob/main/docs/verification.txt):

```text
$ python3 -c "import csv;f=list(csv.DictReader(open('outputs/player_before_forehand_screened.csv')));b=list(csv.DictReader(open('outputs/player_before_backhand_screened.csv')));assert len(f)==18 and len(b)==19;assert sum(r['artifact']=='no' for r in f)==14;import os;assert all(os.path.getsize('outputs/'+x)>50000 for x in ['pose_check.mp4','player_before_forehand_annotated.mp4','player_before_backhand_annotated.mp4']);t=open('outputs/coaching_report.md').read();assert 'No cue is supported' in t and '101.4' in t;print('TENNIS OK')"

TENNIS OK

[exit code 0]
```

