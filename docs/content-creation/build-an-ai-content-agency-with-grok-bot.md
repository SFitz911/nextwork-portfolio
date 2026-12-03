# Build an AI Content Agency with Grok Bot

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-an-ai-content-agency-with-grok-bot](https://github.com/SFitz911/nextwork-build-an-ai-content-agency-with-grok-bot) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/0660a79f-6254-41d5-84d8-5ab4eb9e17d1) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an AI Content Agency with Grok Bot](https://nextwork.ai/projects/0660a79f-6254-41d5-84d8-5ab4eb9e17d1) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Content Creation  
**Status:** 🟡 Partially completed

## Overview

Splitting content work into labelled stages with an approval gate before publishing keeps an AI agency from posting things nobody checked. I ran the stages for a made-up client and then switched to a second niche to see whether the setup carried over.

## Summary

Ran a staged content-agency workflow in a local chat stand-in for a made-up client (a bookkeeping app for food trucks): research and plan, prospects, X and LinkedIn drafts, a publish checklist that confirms nothing was posted, then the research and plan redone for a second made-up niche. Partial: no Grok Bot desktop, Buffer, or X/LinkedIn accounts, nothing scheduled, and the model skipped the prospects stage, marked nothing as unverified and reused the first client's name for the second niche.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-content-agency-with-grok-bot/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: each labelled stage, the two drafts, the approval list, and the second-niche research and plan.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-content-agency-with-grok-bot/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Ledgerly' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Grok Bot with Buffer, X and LinkedIn or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No real research sources, no prospect evidence, no scheduler or social accounts; nothing is posted anywhere.

---

Original project: <https://nextwork.ai/projects/0660a79f-6254-41d5-84d8-5ab4eb9e17d1> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-ai-content-agency-with-grok-bot/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Ledgerly' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.03s
CHAT OK

[exit code 0]
```

