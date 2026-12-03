# Find Student Discounts with AI

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-find-student-discounts-with-ai](https://github.com/SFitz911/nextwork-find-student-discounts-with-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/60dea08b-8bdb-4824-8bec-e2f3acc8893e) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Find Student Discounts with AI](https://nextwork.ai/projects/60dea08b-8bdb-4824-8bec-e2f3acc8893e) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

Student deals are scattered, and the useful output is a ranked list that says what proof each deal needs. I asked for that for a made-up student, with no personal details in the shared version.

## Summary

Described a made-up community college student in a local chat stand-in and asked for the kinds of student deals to check, the proof each needs, a claim list table ranked by value, a top three with steps, and a shareable version for a coding club. Partial: no Claude account or web search, nothing was claimed, and the 'ranked' table wasn't ranked: every row said student ID for both what to check and proof needed. The examples included a tool name that's out of date.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-student-discounts-with-ai/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the deal types, the claim list, the top three with steps and the club version.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-student-discounts-with-ai/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'coding club' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No current offers were checked and nothing was claimed. The model can't see live prices or terms, and it says so.

---

Original project: <https://nextwork.ai/projects/60dea08b-8bdb-4824-8bec-e2f3acc8893e> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-student-discounts-with-ai/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'coding club' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

