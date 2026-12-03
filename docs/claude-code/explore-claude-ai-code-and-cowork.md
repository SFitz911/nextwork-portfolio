# Explore Claude.ai, Code, and Cowork

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-explore-claude-ai-code-and-cowork](https://github.com/SFitz911/nextwork-explore-claude-ai-code-and-cowork) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/e7423efe-5ed7-5773-8e0c-5f8f7fb4e5cc) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Explore Claude.ai, Code, and Cowork](https://nextwork.ai/projects/e7423efe-5ed7-5773-8e0c-5f8f7fb4e5cc) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude Code  
**Status:** 🟡 Partially completed

## Overview

Chat, a coding agent and a desktop file helper suit different jobs. I gave all three kinds of request the same made-up salary data and checked the pages in a real browser instead of trusting the reply.

## Summary

Tried three ways of working in a local chat stand-in with made-up cloud salary numbers: an inline-SVG chart page, a Chart.js dashboard, a folder layout and summary.md for a messy folder, and a when-to-use-which cheat sheet. Both pages were opened in headless Chrome: the Chart.js dashboard drew both charts (with one config error), but the SVG chart's bars were all the same width. Partial: no Claude.ai, Claude Code or Cowork, and nothing was written to a real folder.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-explore-claude-ai-code-and-cowork/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the four requests and replies.
- `docs/artifacts/`: the two saved pages.
- `docs/artifact-check.txt`: what headless Chrome actually rendered for each page.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-explore-claude-ai-code-and-cowork/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude.ai, Claude Code and Cowork or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no separate coding agent or desktop file helper: the same local chat model answered all three kinds of request, and the folder layout is a proposal only.

---

Original project: <https://nextwork.ai/projects/e7423efe-5ed7-5773-8e0c-5f8f7fb4e5cc> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-explore-claude-ai-code-and-cowork/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

