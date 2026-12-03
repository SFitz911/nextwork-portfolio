# Study Smarter with Gemini Notebook

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-study-smarter-with-gemini-notebook](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/818f95fc-2a57-4dc7-be6c-273a211f1a3b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Study Smarter with Gemini Notebook](https://nextwork.ai/projects/818f95fc-2a57-4dc7-be6c-273a211f1a3b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed

## Overview

Study help is only trustworthy if every claim can be traced to a source. This run holds a small model to five numbered notes and checks whether it can tell what it made up.

## Summary

Rerun with my own notes (a made-up 'models that generalise' lecture, five numbered notes) and my own prompts, in a local chat stand-in on qwen2.5:3b. Steps: ground the answers in the notes, explain overfitting with per-sentence note tags, check which claims aren't supported, then scenarios and flashcards built from my quiz mistakes. My review (docs/review.md) found the model's tags were sentence counters, not note numbers. Its self-check missed an unsupported claim, two scenarios were duplicates with wrong answers, and no flashcards were written. Partial because there's no Google account or notebook, so there are no linked citations, uploads, mind map, quiz or flashcards UI, and the model failed the grounding test.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook/blob/main/docs/verification.txt).

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: my own prompts for a made-up person (none copied from the guide), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the notes, the tagged explanation, the self-check, the scenarios and the answers.
- `docs/review.md`: my check of every reply against the notes.

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays my prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'generalise' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Gemini Notebook or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no notebook app: no uploaded lecture, no clickable citations, no mind map, quiz score, flashcards UI, video recap or sharing. The model's citations and self-check were unreliable, as documented.

---

Original project: <https://nextwork.ai/projects/818f95fc-2a57-4dc7-be6c-273a211f1a3b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && test -s docs/review.md && grep -q 'generalise' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.03s
CHAT OK

[exit code 0]
```

