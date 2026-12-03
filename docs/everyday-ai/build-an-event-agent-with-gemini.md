# Build an Event Agent with Gemini

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-an-event-agent-with-gemini](https://github.com/SFitz911/nextwork-build-an-event-agent-with-gemini) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/5925c1b3-58e5-40fc-9608-c04eeec3ed96) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an Event Agent with Gemini](https://nextwork.ai/projects/5925c1b3-58e5-40fc-9608-c04eeec3ed96) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

An event plan is only useful if the numbers add up and the fallback really is different. I gave the model a made-up party with a fixed budget and checked its sums, its invitation render and its Plan B.

## Summary

Planned a made-up 30th birthday dinner (14 guests, Minneapolis, about $60 a head) in a local chat stand-in: what to look for and ask venues, a comparison of three made-up venues, an SVG invitation (rendered in headless Chrome), a full plan with timeline, budget and checklist, and a Plan B after the venue fell through. Partial: no Google Maps or real venues, and the model's budget came to $1,940 (about $139 a head), the invitation's title runs off the card, and Plan B still booked the same restaurant.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-event-agent-with-gemini/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: venue questions and comparison, the invitation, the full plan and the Plan B.
- `docs/artifacts/`: the invitation SVG.
- `docs/renders/`: the invitation rendered in headless Chrome.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-event-agent-with-gemini/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/renders/b3cb6689-1.png && echo CHAT OK
```

## What isn't done, and why

This doesn't use Gemini with Google Maps or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No map search or real venue data; the three venues are invented and given in the prompt.

---

Original project: <https://nextwork.ai/projects/5925c1b3-58e5-40fc-9608-c04eeec3ed96> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-event-agent-with-gemini/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/renders/b3cb6689-1.png && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

