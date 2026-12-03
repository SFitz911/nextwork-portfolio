# Intro to Linear Agents + Claude

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-intro-to-linear-agents-plus-claude](https://github.com/SFitz911/nextwork-intro-to-linear-agents-plus-claude) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/a75b2459-1194-4fa5-9145-0cd7b7846f47) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Intro to Linear Agents + Claude](https://nextwork.ai/projects/a75b2459-1194-4fa5-9145-0cd7b7846f47) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

Talking to an issue tracker in plain language only helps if the board stays correct after every change. I set up five made-up issues for a recipe app (one deliberately a duplicate) and checked the board after each request.

## Summary

Ran a made-up issue board (five issues for a recipe app) in a local chat stand-in that acts as the board keeper: created the issues, moved two by chat, asked for a standup status, asked it to spot a duplicate, and wrote and ran a 'Monday sweep' routine. Partial: no Linear workspace, Linear Agent, triage trial or MCP link, and the model scrambled the description column and only restated the routine when asked to run it.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-intro-to-linear-agents-plus-claude/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the board after creation and after the moves, the duplicate suggestion, the Monday-sweep routine and the attempt to run it.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-intro-to-linear-agents-plus-claude/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'CRB-5' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Linear and Claude Desktop or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no real tracker, no automatic duplicate detection and no MCP connection; the board is a table the model reprints.

---

Original project: <https://nextwork.ai/projects/a75b2459-1194-4fa5-9145-0cd7b7846f47> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-intro-to-linear-agents-plus-claude/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'CRB-5' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

