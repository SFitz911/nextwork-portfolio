# Automating Google Workspace with Claude

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-automating-google-workspace-with-claude](https://github.com/SFitz911/nextwork-automating-google-workspace-with-claude) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f8df67b2-1bf2-4c8b-80cf-1e87420f44ce) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automating Google Workspace with Claude](https://nextwork.ai/projects/f8df67b2-1bf2-4c8b-80cf-1e87420f44ce) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

A plan built from one source misses things; adding the calendar, meeting notes and task list should change the priorities and the schedule. I tested that with a made-up bakery ops coordinator, then made the model keep two documents in sync after a late change.

## Summary

Ran my own office-plan scenario (a made-up bakery ops coordinator) in a local chat stand-in: inbox-only plan first, then calendar, notes and task list added, a sourced timed plan, a self-check, two paste-ready files (Daily brief, Action list) and a late change applied to both. Partial: no Claude account or Google connectors, and the small model planned work during a 13:00-14:30 dentist block and only half-applied the late change.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-google-workspace-with-claude/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the inbox-only plan, the four-source timed plan with source tags, the self-check, the Daily brief and Action list, and the late-change update.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-google-workspace-with-claude/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Daily brief\|Daily Brief' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude with Google Workspace or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. Gmail, Calendar, Docs and Sheets connectors aren't used; the 'files' are plain text in the chat.

---

Original project: <https://nextwork.ai/projects/f8df67b2-1bf2-4c8b-80cf-1e87420f44ce> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-google-workspace-with-claude/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Daily brief\|Daily Brief' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.03s
CHAT OK

[exit code 0]
```

