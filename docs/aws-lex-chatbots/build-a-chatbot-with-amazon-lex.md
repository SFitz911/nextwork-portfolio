# Build a Chatbot with Amazon Lex

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-chatbot-with-amazon-lex](https://github.com/SFitz911/nextwork-build-a-chatbot-with-amazon-lex) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/143bcc99-ef5a-58e7-96f0-45d7c00b761a) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Chatbot with Amazon Lex](https://nextwork.ai/projects/143bcc99-ef5a-58e7-96f0-45d7c00b761a) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Let's set up your very own chatbot... in just one hour!*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** 🟡 Partially completed. I defined the bot (WelcomeIntent with message variations, a customized FallbackIntent, and initial responses for the secret mission) as code and tested it in my local Lex V2 simulator. The Lex V2 Terraform validates but wasn't deployed (no AWS account).

## Overview

Part 1 of the Lex series. You create BankerBot, a WelcomeIntent trained on greeting utterances, and a FallbackIntent for anything the bot doesn't understand. Responses use message groups with variations so the bot doesn't sound robotic.

**The guide's goals:**

- Part 1: You are here!
- Part 2: Add Custom Slots to a Lex Chatbot
- Part 3: Connect Amazon Lex with Lambda
- Part 4: Save User Info with a Lex Chatbot

## Skills & tools

Amazon Lex V2, Conversational AI, Intents & utterances, NLU, Python, pytest, Terraform

## What I built

- `bot/bankerbot.json`: bot definition (locale, idle timeout, a 0.40 confidence threshold, WelcomeIntent, and FallbackIntent with variations).
- `simulator/lexsim.py`: the local Lex V2-style runtime (shared across the series).
- `tests/test_part1.py`: greeting variations, fuzzy matching, and fallback.
- `lex.tf`: `aws_lexv2models_bot`, bot locale, and WelcomeIntent.

## Steps (following the NextWork guide)

1. Set up your Lex chatbot
2. Create your first intent
3. Manage FallbackIntent
4. WOAH! Did you just complete a project?

## How to run

```bash
pip install pytest
pytest -q tests          # scripted conversations against the bot definition + Lambda
python3 chat.py          # chat with BankerBot locally
terraform init && terraform validate   # real Lex V2 resources (apply needs an AWS account)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-chatbot-with-amazon-lex/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\ngood morning\nhey there\nwhat is the weather on mars\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc
```

## What isn't done, and why

Amazon Lex needs an AWS account, which I didn't create (no new accounts or spending). So the bot is defined as code: a Lex V2-style `bot/bankerbot.json` plus Terraform for the real Lex V2 resources, validated but not applied. The conversation logic runs in a local simulator I wrote (`simulator/lexsim.py`), which does utterance matching, slot elicitation, confirmation, contexts, and the Lambda code hook using Lex V2's event and response format. That's not Lex's ML-based NLU. Utterance matching here is template- and similarity-based.

---

Original project: <https://nextwork.ai/projects/143bcc99-ef5a-58e7-96f0-45d7c00b761a> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-chatbot-with-amazon-lex/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\ngood morning\nhey there\nwhat is the weather on mars\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc

...                                                                      [100%]
3 passed in 0.01s
BankerBot (type 'quit' to exit)
you> Hello
bot> Hello! BankerBot here. Ask me about your account balance or a transfer.
you> good morning
bot> Hi! I'm BB, the Banking Bot. How can I help you today?
you> hey there
bot> Hello! BankerBot here. Ask me about your account balance or a transfer.
you> what is the weather on mars
bot> Sorry, I am having trouble understanding. Can you describe what you'd like to do in a few words? I can help you find your account balance, transfer funds and make a payment.
Success! The configuration is valid.


[exit code 0]
```

