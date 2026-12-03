# Set Up Multiple Slots in a Lex Chatbot

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-set-up-multiple-slots-in-a-lex-chatbot](https://github.com/SFitz911/nextwork-set-up-multiple-slots-in-a-lex-chatbot) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/13cfd692-9802-5c98-ada7-92fde8b30a99) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up Multiple Slots in a Lex Chatbot](https://nextwork.ai/projects/13cfd692-9802-5c98-ada7-92fde8b30a99) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Get your chatbot to transfer money between accounts!*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** 🟡 Partially completed. I implemented the TransferFunds intent with three slots (source, target, amount), a confirmation prompt, and a decline path, with Lambda validation. It's tested in the local simulator. Lex Terraform validates but wasn't deployed.

## Overview

The final build part: BankerBot moves money. `TransferFunds` collects three slots (two reuse the `accountType` slot type, one is `AMAZON.Number`), asks the user to confirm before acting, handles 'no', and the Lambda rejects transfers between the same account.

**The guide's goals:**

- 💬 Define intents
- 🔀 Provide variations in your bot's responses
- 🌟 Set up a custom slot type
- 🤝 Connect your chatbot with AWS Lambda
- 🚁 Set up context carryover between intents
- Part 1: Build a Chatbot with Amazon Lex
- Part 2: Add Custom Slots to a Lex Chatbot
- Part 3: Connect Amazon Lex with Lambda

## Skills & tools

Amazon Lex V2, Conversational AI, Intents & utterances, NLU, Python, pytest, Terraform, Multi-slot intents, Confirmation prompts, Input validation

## What I built

- `bot/bankerbot.json`: TransferFunds (utterances with all three slots inline, prompts, confirmation and declination responses).
- `lambda/lambda_function.py`: `transfer_funds` with a same-account validation.
- `tests/test_part5.py`: step-by-step elicitation, the all-in-one utterance, decline, and the validation failure.

## Steps (following the NextWork guide)

1. Set up a new Lex chatbot
2. Create the new TransferFunds intent
3. Cool features in Amazon Lex
4. Deploy your bot in seconds
5. Delete Your Resources!

## How to run

```bash
pip install pytest
pytest -q tests          # scripted conversations against the bot definition + Lambda
python3 chat.py          # chat with BankerBot locally
terraform init && terraform validate   # real Lex V2 resources (apply needs an AWS account)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-multiple-slots-in-a-lex-chatbot/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc
```

## What isn't done, and why

Amazon Lex needs an AWS account, which I didn't create (no new accounts or spending). So the bot is defined as code: a Lex V2-style `bot/bankerbot.json` plus Terraform for the real Lex V2 resources, validated but not applied. The conversation logic runs in a local simulator I wrote (`simulator/lexsim.py`), which does utterance matching, slot elicitation, confirmation, contexts, and the Lambda code hook using Lex V2's event and response format. That's not Lex's ML-based NLU. Utterance matching here is template- and similarity-based.

---

Original project: <https://nextwork.ai/projects/13cfd692-9802-5c98-ada7-92fde8b30a99> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-multiple-slots-in-a-lex-chatbot/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc

.............                                                            [100%]
13 passed in 0.02s
BankerBot (type 'quit' to exit)
you> Hello
bot> Hi! I'm BB, the Banking Bot. How can I help you today?
you> Check my account balance
bot> For verification purposes, what is your date of birth?
you> 1990-04-21
bot> What type of account would you like to check?
you> savings
bot> Thank you. The balance on your Savings account is $3,868.26 dollars.
Success! The configuration is valid.


[exit code 0]
```

