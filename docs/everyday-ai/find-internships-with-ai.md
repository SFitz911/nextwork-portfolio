# Find Internships with AI

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-find-internships-with-ai](https://github.com/SFitz911/nextwork-find-internships-with-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/bf9da588-3a76-4146-95bf-4901d39b0ba6) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Find Internships with AI](https://nextwork.ai/projects/bf9da588-3a76-4146-95bf-4901d39b0ba6) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

A short career brief should do the filtering for you: the role, location, pay and what to exclude. I wrote one for a made-up student and checked whether it kept the shortlist honest across five made-up postings.

## Summary

Gave a local chat stand-in a career brief for a made-up student (paid data or IT internships, remote or near Columbus, no sales), ran it over five made-up postings, put the fits into a tracker table, asked for a reusable morning prompt and drafted a recruiter message. Partial: no ChatGPT Plus, live search, schedule or Google Sheet. The model picked the right two postings but put the remote one in Columbus, and the draft claims a statistics background the brief doesn't mention.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-internships-with-ai/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the brief, the fit decisions, the tracker table, the morning prompt and the recruiter draft.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-internships-with-ai/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Kestrel' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT with Google Sheets or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. The postings are typed in, not found live. The tracker is a table in the chat, not a sheet, and nothing is scheduled or sent.

---

Original project: <https://nextwork.ai/projects/bf9da588-3a76-4146-95bf-4901d39b0ba6> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-find-internships-with-ai/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Kestrel' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.03s
CHAT OK

[exit code 0]
```

