# Automating daily tasks with ChatGPT

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-automating-daily-tasks-with-chatgpt](https://github.com/SFitz911/nextwork-automating-daily-tasks-with-chatgpt) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/b6fbdf6e-c54f-4008-bd49-cb8f241393c2) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automating daily tasks with ChatGPT](https://nextwork.ai/projects/b6fbdf6e-c54f-4008-bd49-cb8f241393c2) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

Two short daily check-ins (three priorities in the morning, a start-here note at night) are easy to keep up if the prompts work on their own. I tested them with a made-up student's messy week.

## Summary

Set up morning and evening check-in instructions for a made-up student and barista in a local chat stand-in, ran a morning priority pass, an evening recap, asked for two standalone prompts to schedule, and did a Sunday plan for the next week. Partial: no ChatGPT Tasks or scheduling, and the model mixed up shift times, labelled the 9pm prompt 7:30 PM and wrote prompts that depend on this chat's details.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-daily-tasks-with-chatgpt/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the instructions, the morning and evening passes, the two prompts for scheduling and the Sunday table.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-daily-tasks-with-chatgpt/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Sunday' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT Tasks or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. Nothing is scheduled; the 7:30 and 9pm runs would need the vendor's scheduler or cron.

---

Original project: <https://nextwork.ai/projects/b6fbdf6e-c54f-4008-bd49-cb8f241393c2> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-daily-tasks-with-chatgpt/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Sunday' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

