# Welcome to the Lex Chatbot series!

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-welcome-to-the-lex-chatbot-series](https://github.com/SFitz911/nextwork-welcome-to-the-lex-chatbot-series) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/b8a94149-158f-5c63-9ce2-309eddc98c64) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Welcome to the Lex Chatbot series!](https://nextwork.ai/projects/b8a94149-158f-5c63-9ce2-309eddc98c64) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*In this series, you'll create an AI-powered banking assistant! Designed for absolute beginners.*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** ✅ Completed. This is a concepts lesson (no AWS build): AI, NLU, dialog management, integration. I wrote it up as notes and made the three components concrete with a tiny runnable demo in the local Lex-style simulator.

## Overview

The series kickoff explains what AI is and how a chatbot is built from three parts: natural language understanding, dialog management, and integration. That sets up the BankerBot build in the following projects.

**The guide's goals:**

- Greet users and understand different ways people ask for help
- Recognize specific banking terms and account types
- Retrieve account balances using backend logic
- Remember user information to create smoother conversations
- 🤝 Step-by-step instructions guide you through each project. You've got this!
- 🎥 Live demos of every project on YouTube if you prefer to watch and follow along.
- 📖 Clear explanations of chatbot concepts as we go (no confusing jargon).
- 📝 Line-by-line explanations of any code (no coding experience needed at all).

## Skills & tools

Conversational AI concepts, NLU, Dialog management, Amazon Lex (concepts), Python

## What I built

- `CONCEPTS.md`: notes mapping each chatbot component to Amazon Lex features.
- `demo.py`: a minimal bot showing intent classification, the confidence threshold, and fallback in action (uses `simulator/lexsim.py`).

## Steps (following the NextWork guide)

1. First things first
2. What is AI?
3. How do you build a chatbot?
4. Ready for the first challenge?

## How to run

```bash
python3 demo.py
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-welcome-to-the-lex-chatbot-series/blob/main/docs/verification.txt).

```bash
python3 demo.py
```

---

Original project: <https://nextwork.ai/projects/b8a94149-158f-5c63-9ce2-309eddc98c64> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-welcome-to-the-lex-chatbot-series/blob/main/docs/verification.txt):

```text
$ python3 demo.py

'Hello'                      -> intent=WelcomeIntent   confidence=1.00  reply: Hi! I'm BB, the Banking Bot. How can I help you today?
'hey there can you help'     -> intent=WelcomeIntent   confidence=0.67  reply: Hello! BankerBot here. Ask me about your account balance or a transfer.
'good mornin'                -> intent=FallbackIntent  confidence=0.50  reply: Sorry, I am having trouble understanding. Can you describe what you'd like to do in a few words? I can help you find your account balance, transfer funds and make a payment.
'order me a pizza'           -> intent=FallbackIntent  confidence=0.25  reply: Hmm, I didn't catch that. Try something like 'check my balance' or 'transfer money'.
PASS: greeting recognised, unrelated request falls back

[exit code 0]
```

