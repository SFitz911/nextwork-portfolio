# Automating AI updates on X with Grok

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-automating-ai-updates-on-x-with-grok](https://github.com/SFitz911/nextwork-automating-ai-updates-on-x-with-grok) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/680d8933-f227-456c-bfda-f00e17e43eaf) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automating AI updates on X with Grok](https://nextwork.ai/projects/680d8933-f227-456c-bfda-f00e17e43eaf) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Content Creation  
**Status:** 🟡 Partially completed

## Overview

A daily news scan is only useful if it filters to what you care about and tells you how solid each claim is. I tested that with my own watchlist and a handful of made-up posts, including one off-topic post and one rumour.

## Summary

Set a two-topic watchlist in a local chat stand-in (small open-weight models, AI tools for teachers), pasted five made-up posts (one off-topic, one rumour), asked for a status label, original source and why-it-matters line for each, asked what to verify first, and had it write a daily prompt. Partial: no live X search or Grok Automation, so the posts are pasted by hand, and the model dropped the rumour post instead of labelling it.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-ai-updates-on-x-with-grok/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the watchlist, the pasted posts, the labelled digest, the what-to-check list and the morning prompt.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-ai-updates-on-x-with-grok/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'labnotes' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Grok on X or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no live X search, no 24-hour window and no daily automation; the posts are pasted by hand.

---

Original project: <https://nextwork.ai/projects/680d8933-f227-456c-bfda-f00e17e43eaf> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-ai-updates-on-x-with-grok/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'labnotes' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

