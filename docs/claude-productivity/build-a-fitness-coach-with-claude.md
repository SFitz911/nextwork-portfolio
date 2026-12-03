# Build a Fitness Coach with Claude

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-fitness-coach-with-claude](https://github.com/SFitz911/nextwork-build-a-fitness-coach-with-claude) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/caca1bc1-1f0e-5c1e-b565-4016a028d8ce) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Fitness Coach with Claude](https://nextwork.ai/projects/caca1bc1-1f0e-5c1e-b565-4016a028d8ce) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

A coaching chat is only useful if it keeps to the client's limits: time, kit, budget and food dislikes. This run checks each answer against those limits.

## Summary

A made-up client (Sam) ran through intake, standing instructions, a four-day training week, a tracker page, a week of food and a shopping list, all prompts in my own words, in a local chat stand-in on qwen2.5:3b. Intake and the training week are usable, including the 30-minute Wednesday. The tracker HTML was cut off at the reply length limit, so no page was saved. The eating plan includes tuna despite 'no fish' and costs about double the $70 budget, and the shopping list never came. My review is in docs/review.md. Partial because there's no Claude account or artifacts, and the model failed the page and the food constraints.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-fitness-coach-with-claude/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the full conversation.
- `docs/review.md`: my check of each reply against Sam's limits (what passed, what broke).

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-fitness-coach-with-claude/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'Sam' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude.ai or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There are no Claude projects or artifacts: the tracker page was cut off by the stand-in's reply length, so nothing interactive exists. The food plan broke the no-fish and budget rules.

---

Original project: <https://nextwork.ai/projects/caca1bc1-1f0e-5c1e-b565-4016a028d8ce> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-fitness-coach-with-claude/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'Sam' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

