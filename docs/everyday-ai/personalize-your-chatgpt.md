# Personalize Your ChatGPT

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-personalize-your-chatgpt](https://github.com/SFitz911/nextwork-personalize-your-chatgpt) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Personalize Your ChatGPT](https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

Personalisation means you stop re-explaining yourself. The test is a fresh chat that already knows who you are and how you want answers.

## Summary

Rerun with my own prompts for a made-up user (Dana, IT lead at a dental group), in a local chat stand-in on qwen2.5:3b. Before any settings, the assistant had to ask for context. An interview produced a short about-me note, which was saved as standing instructions plus one memory. In a fresh chat it recalled role, use and format, answered in bullets and ended with one next step. My review is in docs/review.md. Partial because there's no ChatGPT account (no real settings screens or memory feature), and the secret mission's portable profile wasn't produced.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-personalize-your-chatgpt/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: before settings, the interview, the saved instructions and memory, then the fresh-chat check.
- `docs/review.md`: what worked and the filler it added.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-personalize-your-chatgpt/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'Dana' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. ChatGPT's settings screens aren't reproduced, and the secret mission (a portable profile for several assistants) wasn't done.

---

Original project: <https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-personalize-your-chatgpt/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'Dana' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

