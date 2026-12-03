# Getting Started with Grok

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-getting-started-with-grok](https://github.com/SFitz911/nextwork-getting-started-with-grok) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/7e3a5b5e-fdde-4b62-aaf3-432afec37503) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Getting Started with Grok](https://nextwork.ai/projects/7e3a5b5e-fdde-4b62-aaf3-432afec37503) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

Social posts about a product mix ads, deals and real experience, so a useful verdict needs a bias check and a count of repeated points weighed against how you'll use it. I tried that with five made-up posts about made-up earbuds.

## Summary

Pasted five made-up posts about made-up running earbuds into a local chat stand-in, asked for a summary by handle, a paid/bias audit, a verdict for my use (count repeated points, then buy / wait / skip) and an HTML comparison table against two made-up rivals. The table was checked in headless Chrome. Partial: no live X search or links, and the model labelled almost every post as possibly paid, including plain complaints. It gave 'wait' without counting points, and the table's rows and columns don't line up.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-grok/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the summary, the bias audit, the verdict and the comparison page.
- `docs/artifacts/`: the comparison page.
- `docs/artifact-check.txt`: what headless Chrome rendered.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-grok/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK
```

## What isn't done, and why

This doesn't use Grok with live X search or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. The posts are pasted by hand, not found live, so there are no links or dates to check.

---

Original project: <https://nextwork.ai/projects/7e3a5b5e-fdde-4b62-aaf3-432afec37503> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-grok/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

