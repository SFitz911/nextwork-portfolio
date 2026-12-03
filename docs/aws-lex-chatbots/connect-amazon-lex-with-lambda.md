# Connect Amazon Lex with Lambda

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-connect-amazon-lex-with-lambda](https://github.com/SFitz911/nextwork-connect-amazon-lex-with-lambda) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/05a8853b-a1e0-5be3-a93f-adeecd72e61c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Connect Amazon Lex with Lambda](https://nextwork.ai/projects/05a8853b-a1e0-5be3-a93f-adeecd72e61c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Watch the magic happen once you connect Lex with Lambda!*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** 🟡 Partially completed. I wrote the Python Lambda fulfillment code hook (Lex V2 event and response format) and wired it to CheckBalance. It's tested directly and through the local simulator. The Lambda and Lex Terraform validates but wasn't deployed.

## Overview

Part 3 gives BankerBot a brain. When CheckBalance has all its slots, Lex invokes a Lambda function (the fulfillment code hook) that 'looks up' the balance (a random number, as in the guide) and closes the dialog with the answer.

**The guide's goals:**

- 💬 Define intents
- 🔀 Provide variations in your bot's responses
- 🌟 Set up a custom slot type
- 🧪 Build and test your bot using text and speech
- Part 1: Build a Chatbot with Amazon Lex
- Part 2: Add Custom Slots to a Lex Chatbot
- Part 3: You are here!
- Part 4: Save User Info with a Lex Chatbot

## Skills & tools

Amazon Lex V2, Conversational AI, Intents & utterances, NLU, Python, pytest, Terraform, AWS Lambda, Fulfillment code hooks, Serverless

## What I built

- `lambda/lambda_function.py`: `lambda_handler` → `dispatch` → `check_balance`, which reads slots from `sessionState.intent.slots` and returns a `Close` dialog action.
- `lex.tf`: adds the Lambda (archive_file zip), its role, and a `lambda:InvokeFunction` permission for `lexv2.amazonaws.com`.
- `tests/test_part3.py`: fulfillment through the bot, plus a direct Lex V2 event test.

## Steps (following the NextWork guide)

1. Set up a new Lex chatbot
2. Create Your AWS Lambda Function
3. Connect AWS Lambda with Amazon Lex
4. Connect your CheckBalance intent with your Lambda function

## How to run

```bash
pip install pytest
pytest -q tests          # scripted conversations against the bot definition + Lambda
python3 chat.py          # chat with BankerBot locally
terraform init && terraform validate   # real Lex V2 resources (apply needs an AWS account)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-connect-amazon-lex-with-lambda/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc
```

## What isn't done, and why

Amazon Lex needs an AWS account, which I didn't create (no new accounts or spending). So the bot is defined as code: a Lex V2-style `bot/bankerbot.json` plus Terraform for the real Lex V2 resources, validated but not applied. The conversation logic runs in a local simulator I wrote (`simulator/lexsim.py`), which does utterance matching, slot elicitation, confirmation, contexts, and the Lambda code hook using Lex V2's event and response format. That's not Lex's ML-based NLU. Utterance matching here is template- and similarity-based.

---

Original project: <https://nextwork.ai/projects/05a8853b-a1e0-5be3-a93f-adeecd72e61c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-connect-amazon-lex-with-lambda/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc

........                                                                 [100%]
8 passed in 0.01s
BankerBot (type 'quit' to exit)
you> Hello
bot> Hello! BankerBot here. Ask me about your account balance or a transfer.
you> Check my account balance
bot> For verification purposes, what is your date of birth?
you> 1990-04-21
bot> What type of account would you like to check?
you> savings
bot> Thank you. The balance on your Savings account is $3,225.97 dollars.
Success! The configuration is valid.


[exit code 0]
```

