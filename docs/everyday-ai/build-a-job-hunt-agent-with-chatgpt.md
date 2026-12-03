# Build a job hunt agent with ChatGPT

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-job-hunt-agent-with-chatgpt](https://github.com/SFitz911/nextwork-build-a-job-hunt-agent-with-chatgpt) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/70569d0a-373a-467f-951d-a9cc7e27efb4) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a job hunt agent with ChatGPT](https://nextwork.ai/projects/70569d0a-373a-467f-951d-a9cc7e27efb4) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

An AI-written resume or cover letter is only safe to send if every claim can be traced back to something true. I made the model map each claim to a resume line, using made-up job ads and a made-up resume.

## Summary

Used a local chat stand-in with two made-up job ads and a made-up resume: shared skills by ad, a truthful resume rewrite, a gap check with one skill to learn first, and a cover letter with each claim mapped to a resume line. Partial: no ChatGPT search for real postings, no files, and the model listed Python as missing although it's on the resume and the letter claimed SQL use at the help desk, which the resume doesn't say.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-job-hunt-agent-with-chatgpt/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the shared skills, the rewrite, the gap check and the cover letter with its claim list.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-job-hunt-agent-with-chatgpt/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Northwind' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No live job search or links, and no ATS-friendly resume file; everything is text in the chat.

---

Original project: <https://nextwork.ai/projects/70569d0a-373a-467f-951d-a9cc7e27efb4> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-job-hunt-agent-with-chatgpt/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Northwind' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

