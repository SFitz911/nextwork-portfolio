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

*Create a Claude Free account and refine a thank-you message in your first chat.*

**Category:** Learning › Claude for Work & Life  
**Status:** 🟡 Partially completed. The guide's three prompts ran in a local chat stand-in. The vague first request produced a generic neighbourly note, which shows the problem the guide wants you to see. The detailed rewrite came back as a two-sentence thank-you for bringing in the mail, and the casual follow-up ended with an offer to return the favour. Secret mission: the chat was renamed "Neighbor Thank-You Message" and reopened from disk with all turns saved. Partial because there's no Claude account; the app and model are local stand-ins.

## Overview

A vague prompt leaves the important details to the model. Adding the purpose, length and tone turns a generic note into one you'd actually send. This run shows both the vague and the specific versions, then saves, renames and reopens the conversation like a chat history would.

**The guide's goals:**

- 🔐 A personal Claude account you sign in to in Google Chrome, where you type a message and get a reply.
- 🌫️ A visible first response that shows how a vague prompt leaves important details open to interpretation.
- ✉️ A polished two-sentence message that thanks your neighbor for bringing in your mail while you were away.
- 💎 Secret Mission: Rename the finished conversation to Neighbor Thank-You Message and reopen it from your chat history.
- An email inbox you can open during Step 1, such as a free Gmail account .
- Google Chrome on your computer.
- A mobile number that receives text messages if Claude asks you to verify one.

## Skills & tools

Prompt engineering, Iterative prompting, Python, Local LLMs (Ollama)

## What I built

- `chat.py`: a small local stand-in for the vendor's chat app. It has saved conversations you can rename, list and reopen, custom instructions, a memory file read by every new chat, and artifacts saved as files. It runs on qwen2.5:3b through Ollama. `test_chat.py` covers it offline.
- `session.json`: the guide's prompts in order (fictional details filled in), run with `python chat.py run session.json`, which writes `docs/transcript.md`.
- `docs/transcript.md`: the vague request, the two-sentence rewrite and the casual version with an offer to return the favour, then the rename to "Neighbor Thank-You Message" and the reopened chat.
- `docs/transcript-run1-ignored-instruction.md`: the first run on the same model, where it ignored the two-sentence instruction and wrote a long catch-up note instead. It was rerun with the same prompts and both runs are kept.

## Steps (following the NextWork guide)

1. Set Up Your Claude Account
2. Send a First Vague Request
3. Improve the Message with Clear Details

## How to run

```bash
# needs Ollama with qwen2.5:3b
python chat.py run session.json      # replays the guide's prompts, writes docs/transcript.md
python chat.py list | python chat.py show <id>
python -m pytest -q test_chat.py
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Neighbor Thank-You Message' docs/transcript.md && echo CHAT OK
```

## What isn't done, and why

This doesn't use Claude.ai or its account: the app is a local stand-in and the model is qwen2.5:3b, which is much weaker than the vendor's model. Features that only exist in the vendor's product aren't reproduced. There's no account sign-up, Chrome sign-in or phone verification, and the casual follow-up came out three sentences long.

---

Original project: <https://nextwork.ai/projects/b5924191-5f90-4064-8f5c-87f3c01b7412> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-getting-started-with-claude-ai/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_chat.py && test -s docs/transcript.md && grep -q 'Neighbor Thank-You Message' docs/transcript.md && echo CHAT OK

...                                                                      [100%]
3 passed in 0.02s
CHAT OK

[exit code 0]
```

