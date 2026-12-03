# Save User Info with a Lex Chatbot

| | |
|---|---|
| **Category** | AWS Chatbots (Amazon Lex) |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-save-user-info-with-a-lex-chatbot](https://github.com/SFitz911/nextwork-save-user-info-with-a-lex-chatbot) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/19e304aa-a759-5670-97ff-e3e1c45436eb) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Save User Info with a Lex Chatbot](https://nextwork.ai/projects/19e304aa-a759-5670-97ff-e3e1c45436eb) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Get your chatbot to remember a user's personal details!*

**Category:** Learning › AWS Chatbots (Amazon Lex)  
**Status:** 🟡 Partially completed. I implemented context carryover: CheckBalance emits `contextCheckBalance` with the date of birth, and a FollowupCheckBalance intent reuses it. It's tested in the local simulator with the real Lambda code. Lex Terraform validates but wasn't deployed.

## Overview

Part 4 makes BankerBot remember. After a balance check, an **output context** (`contextCheckBalance`) stores the verified date of birth for a few turns. A new `FollowupCheckBalance` intent ('How about my savings account?') only activates while that context is live, and fills `dateOfBirth` from it, so the user isn't asked again.

**The guide's goals:**

- 💬 Define intents
- 🔀 Provide variations in your bot's responses
- 🌟 Set up a custom slot type
- 🤝 Connect your chatbot with AWS Lambda
- Part 1: Build a Chatbot with Amazon Lex
- Part 2: Add Custom Slots to a Lex Chatbot
- Part 3: Connect Amazon Lex with Lambda

## Skills & tools

Amazon Lex V2, Conversational AI, Intents & utterances, NLU, Python, pytest, Terraform, Contexts, Session state, Dialog management

## What I built

- `bot/bankerbot.json`: CheckBalance `outputContexts`, plus FollowupCheckBalance with `inputContexts` and a default value from the context.
- `lambda/lambda_function.py`: returns `activeContexts` with `contextAttributes.dateOfBirth`, and adds a `followup_check_balance` handler.
- `tests/test_part4.py`: the follow-up skips the DOB question, and without an active context the bot must re-verify.

## Steps (following the NextWork guide)

1. Set up a new Lex chatbot
2. Remember information stored in CheckBalance
3. Create the FollowupCheckBalance intent
4. Finishing Touches for FollowupCheckBalance

## How to run

```bash
pip install pytest
pytest -q tests          # scripted conversations against the bot definition + Lambda
python3 chat.py          # chat with BankerBot locally
terraform init && terraform validate   # real Lex V2 resources (apply needs an AWS account)
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-save-user-info-with-a-lex-chatbot/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc
```

## What isn't done, and why

Amazon Lex needs an AWS account, which I didn't create (no new accounts or spending). So the bot is defined as code: a Lex V2-style `bot/bankerbot.json` plus Terraform for the real Lex V2 resources, validated but not applied. The conversation logic runs in a local simulator I wrote (`simulator/lexsim.py`), which does utterance matching, slot elicitation, confirmation, contexts, and the Lambda code hook using Lex V2's event and response format. That's not Lex's ML-based NLU. Utterance matching here is template- and similarity-based.

---

Original project: <https://nextwork.ai/projects/19e304aa-a759-5670-97ff-e3e1c45436eb> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-save-user-info-with-a-lex-chatbot/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests && printf 'Hello\nCheck my account balance\n1990-04-21\nsavings\n' | /workspace/nextwork-portfolio/.venv/bin/python chat.py && TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache terraform init -backend=false -input=false >/dev/null && terraform validate -no-color; rc=$?; rm -rf .terraform .terraform.lock.hcl .build; exit $rc

..........                                                               [100%]
10 passed in 0.03s
BankerBot (type 'quit' to exit)
you> Hello
bot> Hi! I'm BB, the Banking Bot. How can I help you today?
you> Check my account balance
bot> For verification purposes, what is your date of birth?
you> 1990-04-21
bot> Which account: checking, savings or credit?
you> savings
bot> Thank you. The balance on your Savings account is $1,814.48 dollars.
Success! The configuration is valid.


[exit code 0]
```

