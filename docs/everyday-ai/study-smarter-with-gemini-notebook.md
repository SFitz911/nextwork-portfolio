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

*Turn a Harvard AI lecture into a recap, quiz and flashcards you'll actually use.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed. The guide's source-grounded study steps ran in a local chat stand-in over fictional lecture notes: a cited three-paragraph explanation of overfitting, then quiz-mistake revision prompts. Partial because there's no Google account or Gemini Notebook. That means no uploaded lecture recording or slides, no linked citations, no mind map, no quiz score or flashcards UI, no video recap and no notebook sharing.

## Overview

Grounding answers in your own lecture sources, and checking every claim against a numbered citation, is what makes AI study help trustworthy. This run pastes fictional lecture notes as numbered sources and holds the model to them.

**The guide's goals:**

- A Gemini Notebook that holds your lecture notes, slides and recording in one place, with every answer linking back to where it came from.
- A mind map of the lecture so you can see how the ideas connect.
- A quiz score and flashcards made only from the questions you missed.
- Secret Mission: Turn the lecture into a 60-second video recap and share the notebook with a study buddy so you can quiz each other.
- A personal Google account , 13 or older (or the minimum age where you live)
- A desktop browser
- Free access to Gemini Notebook (you'll open it in Step 1)
- Optional: one lecture's slides or notes. No course material? Step 1 uses the free CS50 AI Lecture 0 material

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: the guide's prompts in order (fictional details filled in), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the numbered fictional sources, a cited explanation of overfitting, and the quiz-mistake revision prompts.

## Steps (following the NextWork guide)

1. Set Up Your Cited Study Notebook
2. Catch an Incomplete Answer with Citations
3. Turn Quiz Mistakes into Targeted Revision

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays the guide's prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && true && echo CHAT OK
```

## What isn't done, and why

This doesn't use Gemini Notebook or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. Gemini Notebook's source upload, mind map, quiz, flashcards, video overview and sharing aren't available locally, and the CS50 lecture was replaced by short fictional notes.

---

Original project: <https://nextwork.ai/projects/818f95fc-2a57-4dc7-be6c-273a211f1a3b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-study-smarter-with-gemini-notebook/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && true && echo CHAT OK

...                                                                      [100%]
3 passed in 0.01s
CHAT OK

[exit code 0]
```

