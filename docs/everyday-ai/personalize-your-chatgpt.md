# Personalize Your ChatGPT

| | |
|---|---|
| **Category** | Everyday AI (ChatGPT, Gemini, Grok, n8n) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-personalize-your-chatgpt](https://github.com/SFitz911/nextwork-personalize-your-chatgpt) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Personalize Your ChatGPT](https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Configure ChatGPT with custom instructions, memory, and tone.*

**Category:** Learning › Everyday AI (ChatGPT, Gemini, Grok, n8n)  
**Status:** 🟡 Partially completed. The guide's personalization steps ran in a local chat stand-in. The memory gap was shown first, then custom instructions (a fictional junior cloud engineer who wants bullets and one next step), a saved memory and a chosen style were applied. In a fresh chat the assistant recalled the saved facts and answered a career question in bullets ending with one concrete next step. Partial because there's no ChatGPT account, and the secret mission's portable Personal AI Profile wasn't produced.

## Overview

Personalization means you stop re-explaining yourself. Custom instructions shape every answer, memory carries facts between chats, and a style setting fixes the tone. The test is a fresh chat that already knows who you are.

**The guide's goals:**

- A personalized ChatGPT that delivers responses tuned to your role and format preferences without you re-explaining yourself every time.
- A trained Memory that carries key facts about your life and work across every new conversation.
- A chosen communication style that matches how you actually like to receive information.
- Secret Mission: Create a portable Personal AI Profile you can use across ChatGPT, Claude, and Gemini for consistent personalization everywhere.

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: the guide's prompts in order (fictional details filled in), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: settings, the memory gap, instructions and style, then the fresh-chat check where the assistant recalled the saved facts and followed the bullet format.

## Steps (following the NextWork guide)

1. Open Your Personalization Settings
2. Write Your Custom Instructions
3. Discover the Memory Gap
4. Set Your Communication Style

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays the guide's prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-personalize-your-chatgpt/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && true && echo CHAT OK
```

## What isn't done, and why

This doesn't use ChatGPT or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. ChatGPT's settings screens aren't reproduced, and the secret mission (a portable Personal AI Profile for ChatGPT, Claude and Gemini) wasn't done.

---

Original project: <https://nextwork.ai/projects/7fbf7294-6243-48f1-af0f-1ecee1172930> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-personalize-your-chatgpt/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && true && echo CHAT OK

...                                                                      [100%]
3 passed in 0.11s
CHAT OK

[exit code 0]
```

