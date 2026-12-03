# Getting Started with Claude AI

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-getting-started-with-claude-ai](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/b5924191-5f90-4064-8f5c-87f3c01b7412) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Getting Started with Claude AI](https://nextwork.ai/projects/b5924191-5f90-4064-8f5c-87f3c01b7412) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

A loose prompt leaves the details to the model. Saying who it's for, why and how long changes the answer. This run shows both versions, then saves, renames and reopens the conversation the way a chat history would.

## Summary

My own three prompts ran in a local chat stand-in on qwen2.5:3b: a loose ask, then a specific two-sentence thank-you to the neighbours for feeding my cat, then a more relaxed version ending with an offer to return the favour. The loose ask gave a generic note. The specific one got the content right but gave two alternatives. The last one reversed the offer. Rename to "Cat-sitting thanks" and reopening from disk both worked. My review is in docs/review.md. Partial because there's no Claude account, and the app and model are local stand-ins.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the loose ask, the specific ask and the relaxed rewrite, then the rename and the reopened chat.
- `docs/review.md`: my turn-by-turn check of what the model followed and what it missed.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Cat-sitting thanks' docs/transcript.md && test -s docs/review.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude.ai or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No account sign-up, sign-in or phone verification. The model gave alternatives instead of one note, and it reversed the closing offer.

---

Original project: <https://nextwork.ai/projects/b5924191-5f90-4064-8f5c-87f3c01b7412> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Cat-sitting thanks' docs/transcript.md && test -s docs/review.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.06s
CHAT OK

[exit code 0]
```

