# Edit Videos with Claude Code

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-edit-videos-with-claude-code](https://github.com/SFitz911/nextwork-edit-videos-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/500af6ec-a904-4057-9002-1b1351d973de) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Edit Videos with Claude Code](https://nextwork.ai/projects/500af6ec-a904-4057-9002-1b1351d973de) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Content Creation  
**Status:** 🟡 Partially completed

## Overview

The boring parts of editing a talking clip (cutting silences, captioning, levelling the audio, making a vertical version) are exactly the parts a script can do the same way every time. I wrote that script and measured the result instead of eyeballing it.

## Summary

I built my own scripted video editor in Python on top of ffmpeg. It finds dead air with silencedetect (gaps of 0.8 s or more, so short natural pauses stay), turns the gaps into padded keep-ranges, and cuts and joins those with trim/concat. It writes an SRT caption file timed to the edited timeline, burns in captions through generated ASS files sized to each output, and normalises loudness to -16 LUFS. One pass exports a 16:9 and a 9:16 version, with the vertical one captioned after cropping so no text is cut off. On my 12-second stand-in clip it removed two gaps (2.0 s and 2.5 s), kept the 0.4 s pause, and gave an 8.2 s edit measured at -16.0 LUFS. 3 tests pass. Partial: Claude Code didn't drive the edit, I wrote the script, and the raw clip is a generated test pattern with tone 'speech' instead of real footage, so the captions are my script lines, not transcription.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-edit-videos-with-claude-code/blob/main/docs/verification.txt).

## Skills & tools

Python, ffmpeg, Audio loudness (EBU R128), Subtitles (SRT/ASS), pytest

## What I built

- `make_raw.sh`: makes the 12 s stand-in clip (test pattern plus tone bursts with 2 s, 0.4 s and 2.5 s gaps).
- `edit.py`: `silences`, `keep_ranges` (padded inverse of the gaps), `captions` (SRT on the edited timeline), `ass` (burn-in subtitles at the real output resolution), `render` (trim/concat, captions, loudnorm, 16:9 and 9:16 outputs) and `loudness` (measured with ebur128).
- `script.json`: my three caption lines.
- `docs/`: `edit-16x9.mp4`, `edit-9x16.mp4`, `captions.srt`, `frames.png` (frames from both versions) and `report.json` (gaps, kept ranges, durations, LUFS).
- `tests/test_edit.py`: gap inversion and padding, caption timing, and the rendered outputs (length, loudness, vertical size).

## How to run

```bash
./make_raw.sh raw.mp4
python edit.py raw.mp4
python -m pytest -q tests
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-edit-videos-with-claude-code/blob/main/docs/verification.txt).

```bash
sh make_raw.sh raw.mp4 && /workspace/nextwork-portfolio/.venv/bin/python edit.py raw.mp4 > /dev/null && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider tests 2>&1 | tail -1 | grep -q '3 passed' && echo VIDEO OK
```

## What isn't done, and why

Claude Code didn't author the edit, and there's no real footage or speech-to-text: the captions come from my own script lines timed to the kept segments. The raw clip is generated.

---

Original project: <https://nextwork.ai/projects/500af6ec-a904-4057-9002-1b1351d973de> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-edit-videos-with-claude-code/blob/main/docs/verification.txt):

```text
$ sh make_raw.sh raw.mp4 && /workspace/nextwork-portfolio/.venv/bin/python edit.py raw.mp4 > /dev/null && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider tests 2>&1 | tail -1 | grep -q '3 passed' && echo VIDEO OK

VIDEO OK

[exit code 0]
```

