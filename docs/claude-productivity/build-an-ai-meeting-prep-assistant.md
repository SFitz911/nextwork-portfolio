# Build an AI Meeting Prep Assistant

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-an-ai-meeting-prep-assistant](https://github.com/SFitz911/nextwork-build-an-ai-meeting-prep-assistant) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/76922e35-99e4-5774-9af9-f4fb886888a5) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an AI Meeting Prep Assistant](https://nextwork.ai/projects/76922e35-99e4-5774-9af9-f4fb886888a5) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

A short brief before each meeting (why it exists, who's coming, what happened last time, what to ask) is easy to skip when you're busy. I tested whether standing instructions plus a pasted calendar could produce those briefs and a negotiating position.

## Summary

Gave a local chat stand-in standing instructions for one-page meeting briefs (made-up product manager, two meetings), produced the briefs, sharpened the vendor call with questions and a counter-offer, and wrote a weekday 7:30 checklist. Partial: no Cowork folder, Google connectors, /schedule or Dispatch, and the model invented a past meeting and listed the designers as hotel representatives.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-meeting-prep-assistant/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the brief template, both briefs, the Seabird questions with a counter-offer, and the 7:30 checklist.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-meeting-prep-assistant/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Seabird' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude Cowork or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No working folder, calendar or Gmail access, no scheduled run, and no phone trigger.

---

Original project: <https://nextwork.ai/projects/76922e35-99e4-5774-9af9-f4fb886888a5> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-meeting-prep-assistant/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Seabird' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

