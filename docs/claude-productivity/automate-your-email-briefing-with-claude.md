# Automate Your Email Briefing with Claude

| | |
|---|---|
| **Category** | Claude for Work & Life |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-automate-your-email-briefing-with-claude](https://github.com/SFitz911/nextwork-automate-your-email-briefing-with-claude) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/b0cc03cc-5e71-5597-b2cf-ca5be03f5b30) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automate Your Email Briefing with Claude](https://nextwork.ai/projects/b0cc03cc-5e71-5597-b2cf-ca5be03f5b30) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed

## Overview

Sorting email into a few fixed piles every morning saves time only if the rules are written down and stay the same day to day. I wrote my own rules, tried them on two days of made-up email, and asked for a saveable briefing.

## Summary

Set sorting rules (Reply needed / Just so you know / Hand to someone else) in a local chat stand-in, sorted a made-up bakery inbox, turned the rules into a reusable checklist with who handles what, sorted a second day's emails, and formatted a dated briefing page. Partial: no Gmail or Notion connectors, no schedule or phone trigger, and the model sorted only three of six emails and then wrote the checklist instead of a briefing.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automate-your-email-briefing-with-claude/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the rules, the first sort, the reusable checklist, the second day's sort and the dated briefing page.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automate-your-email-briefing-with-claude/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'June 3' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude with Gmail and Notion or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no inbox access, no Notion page and no weekday schedule; the briefing is text in the chat.

---

Original project: <https://nextwork.ai/projects/b0cc03cc-5e71-5597-b2cf-ca5be03f5b30> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automate-your-email-briefing-with-claude/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'June 3' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

