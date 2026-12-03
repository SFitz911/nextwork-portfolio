# Build a business idea agent with Grok

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-business-idea-agent-with-grok](https://github.com/SFitz911/nextwork-build-a-business-idea-agent-with-grok) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/471a4e8b-17f3-4917-a64a-731588fd6561) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a business idea agent with Grok](https://nextwork.ai/projects/471a4e8b-17f3-4917-a64a-731588fd6561) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

A business idea check should turn what customers say into an honest verdict, then a plan you can act on. I wrote a handful of made-up student complaints about laundry, asked for a verdict and a plan page, and tested the page's one interactive feature.

## Summary

Tested a made-up business idea (dorm laundry pickup, $15 a bag) in a local chat stand-in: summarised wants and worries from complaints I wrote, got a go/tweak/skip verdict with reasons and what would change its mind, and asked for a single-page plan with a checklist that stays ticked. I tested the page in headless Chrome. Ticks did not survive a reload (a script error, and nothing was written to localStorage), and the verdict isn't on the page. Partial: no live search for real customer posts, and the model said to cut the price to $10 when my notes said students would pay up to $20.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-business-idea-agent-with-grok/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the wants and worries, the verdict, and the page.
- `docs/artifacts/`: the plan page.
- `docs/artifact-check.txt`: my browser test (tick a box, reload, check it's still ticked).
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-business-idea-agent-with-grok/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK
```

## What isn't done, and why

This doesn't use Grok with live search or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no live research, so there are no real customer links. The 'research' is four complaints I made up.

---

Original project: <https://nextwork.ai/projects/471a4e8b-17f3-4917-a64a-731588fd6561> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-business-idea-agent-with-grok/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/artifact-check.txt && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

