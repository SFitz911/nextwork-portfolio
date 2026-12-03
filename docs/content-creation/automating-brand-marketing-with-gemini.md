# Automating Brand Marketing with Gemini

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-automating-brand-marketing-with-gemini](https://github.com/SFitz911/nextwork-automating-brand-marketing-with-gemini) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/5a9a0586-7a81-4d08-8c26-8be524e58234) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automating Brand Marketing with Gemini](https://nextwork.ai/projects/5a9a0586-7a81-4d08-8c26-8be524e58234) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Content Creation  
**Status:** 🟡 Partially completed

## Overview

Saving brand rules once should mean every new promotion comes out on-brand without re-explaining. I wrote rules for a made-up bike shop (no exclamation marks, always the walk-in hours) and checked every caption against them.

## Summary

Gave a local chat stand-in brand notes for a made-up bike repair shop, turned two promotions into caption sets with image ideas (the second in a fresh chat with the same rules), scored the first set against the brand notes, and built a three-post Monday/Wednesday/Friday run. Partial: no Gemini Skill, no image generation, and the model broke its own brand rules (exclamation marks, missing walk-in hours, car emoji for a bike shop) while scoring itself as if it hadn't.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-brand-marketing-with-gemini/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the brand notes, both caption sets with image ideas, the 1-5 scoring and rewrite, and the three-post run.
- `docs/review.md`: my review of how the run went, including what the model got wrong.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-brand-marketing-with-gemini/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Spoke & Pine' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Gemini Gems and Skills or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. No image is generated (only a one-line idea), and the 'skill' is saved instructions in the local app.

---

Original project: <https://nextwork.ai/projects/5a9a0586-7a81-4d08-8c26-8be524e58234> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-automating-brand-marketing-with-gemini/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Spoke & Pine' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

