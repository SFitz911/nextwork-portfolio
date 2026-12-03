# Getting Started with ChatGPT

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-getting-started-with-chatgpt](https://github.com/SFitz911/nextwork-getting-started-with-chatgpt) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/aff83d67-c63c-4deb-8dcb-7b20e9f6a93b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Getting Started with ChatGPT](https://nextwork.ai/projects/aff83d67-c63c-4deb-8dcb-7b20e9f6a93b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

A vague travel request makes the assistant guess; real constraints (who, when, budget, likes and limits) should change the plan, and anything that changes over time should be flagged for checking. I tried that for a made-up weekend in Pittsburgh.

## Summary

Planned a made-up two-person Pittsburgh weekend in a local chat stand-in: a vague ask first, a question about what it had guessed, a constrained rewrite (times, budget, interests, no steep walks), a request to flag anything that changes as 'check before you go', and a rain plan. Partial: no ChatGPT account or web search, and the model invented a 'PNC Arena (Pittsburgh Civic Arena)' as a historic site and never marked a single item 'check before you go'.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-chatgpt/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the vague ask, the follow-up questions, the constrained plan, the check-before-you-go request and the rain plan.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-chatgpt/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Pittsburgh' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no web search or citations, so nothing in the plan is checked against a live source.

---

Original project: <https://nextwork.ai/projects/aff83d67-c63c-4deb-8dcb-7b20e9f6a93b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-chatgpt/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Pittsburgh' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.03s
CHAT OK

[exit code 0]
```

