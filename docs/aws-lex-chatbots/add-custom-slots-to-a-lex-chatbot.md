# Add Custom Slots to a Lex Chatbot

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-add-custom-slots-to-a-lex-chatbot](https://github.com/SFitz911/nextwork-add-custom-slots-to-a-lex-chatbot) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/9b23ef35-9a36-5a21-9a3c-cfa3d61a0e2b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Add Custom Slots to a Lex Chatbot](https://nextwork.ai/projects/9b23ef35-9a36-5a21-9a3c-cfa3d61a0e2b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Let's upgrade your chatbot and help users check their account balance!*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** 🟡 Partially completed. I defined the custom `accountType` slot type (with synonyms) and the CheckBalance intent with two slots and retry and failure handling (secret mission) as code, and tested conversations in the local simulator. Lex V2 Terraform validates but wasn't deployed.

## Overview

Part 2 teaches BankerBot to check balances. A **custom slot type** `accountType` (Checking, Savings, Credit, plus synonyms like 'visa') and a built-in `AMAZON.Date` slot for the date of birth feed a new `CheckBalance` intent. Sample utterances can carry slots inline (`Balance in {accountType}`). For the secret mission, the bot handles errors with retry prompts and a failure response.

**The guide's goals:**

- 💬 Set up a basic intent (WelcomeIntent)
- 📋 Create lists of utterances
- ❌ Handle failures with FallbackIntent
- 🔀 Define a MessageGroup to send variations in your bot's responses
- 🧪 Build and test your bot using text and speech
- Get the user's details i.e. birthday and account type.
- Find the user's account balance figure using those details.
- Return the account balance figure to the user.

## Skills & tools

Amazon Lex V2, Conversational AI, Intents & utterances, NLU, Python, pytest, Terraform, Slots & slot types, Slot elicitation, Error handling

## What I built

- `bot/bankerbot.json`: adds the `accountType` slot type (TopResolution with synonyms) and CheckBalance (utterances, prompts, retries, failure response).
- `tests/test_part2.py`: elicitation order, inline slot plus synonym resolution, and retry then failure.

## Steps (following the NextWork guide)

1. Set up a new Lex chatbot
2. Create a custom slot for account types
3. Create the CheckBalance intent

## How to run

```bash
pip install pytest
pytest -q tests          # scripted conversations against the bot definition + Lambda
python3 chat.py          # chat with BankerBot locally
terraform init && terraform validate   # real Lex V2 resources (apply needs an AWS account)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-add-custom-slots-to-a-lex-chatbot/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc
```

## What isn't done, and why

Amazon Lex needs an AWS account, which I didn't create (no new accounts or spending). So the bot is defined as code: a Lex V2-style `bot/bankerbot.json` plus Terraform for the real Lex V2 resources, validated but not applied. The conversation logic runs in a local simulator I wrote (`simulator/lexsim.py`), which does utterance matching, slot elicitation, confirmation, contexts, and the Lambda code hook using Lex V2's event and response format. That's not Lex's ML-based NLU. Utterance matching here is template- and similarity-based.

---

Original project: <https://nextwork.ai/projects/9b23ef35-9a36-5a21-9a3c-cfa3d61a0e2b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-add-custom-slots-to-a-lex-chatbot/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc

......                                                                   [100%]
6 passed in 0.01s
BankerBot (type 'quit' to exit)
you> Hello
bot> Hey there, I'm BankerBot! I can check your balance or move money. What do you need?
you> Check my account balance
bot> For verification purposes, what is your date of birth?
you> 1990-04-21
bot> Which account: checking, savings or credit?
you> savings
bot> Intent CheckBalance fulfilled
Success! The configuration is valid.


[exit code 0]
```

