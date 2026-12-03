# Set Up An AWS Account

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-set-up-an-aws-account](https://github.com/SFitz911/nextwork-set-up-an-aws-account) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/90e42921-e1f4-5c44-8a1f-394b21d79093) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up An AWS Account](https://nextwork.ai/projects/90e42921-e1f4-5c44-8a1f-394b21d79093) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Set up your AWS account so you're ready to build cloud projects.*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I built account guardrails as Terraform (zero-spend and monthly budgets, an IAM admin user, a strong password policy), applied the IAM parts to a local AWS mock and created the budgets there with an equivalent boto3 script, then checked everything. Creating the account, adding a card, and enabling root MFA (the secret mission) need a human, so they're a checklist only.

## Overview

This is the first step for every AWS project: get an account and make sure it can never surprise you with a bill. Everything that can be automated (budgets with email alerts, an IAM admin user so root can be locked away, a strong password policy) is Terraform. The human-only steps are in a checklist.

**The guide's goals:**

- ☁️ A fully activated AWS account with root user credentials.
- 💰 Billing alerts configured so you never get a surprise charge.
- 🆓 An understanding of the AWS Free Tier.
- 💎 Secret Mission: Add multi-factor authentication to secure your root account like a cloud professional.

## Skills & tools

AWS account setup, AWS Budgets, Billing alerts, AWS Free Tier, IAM, MFA, Terraform, moto (AWS mock)

## What I built

- `main.tf`: `aws_budgets_budget` ($0.01 zero-spend budget plus a $10 monthly budget with an 80% forecast alert), an IAM admin user, and an account password policy.
- `ACCOUNT-CHECKLIST.md`: sign-up, support plan, root MFA (secret mission), billing preferences, Free Tier notes.
- `create_budgets.py`: the same two budgets via boto3. On the mock, Terraform skips the budget resources because moto's Budgets API lacks calls the provider needs, and this script creates them instead.
- `checks.py`: verifies the budgets, admin user, and password policy on the mock. The email-alert notification blocks are covered only by `terraform validate`.

## Steps (following the NextWork guide)

1. Create Your AWS Account
2. Set Up Billing
3. Complete Sign-Up
4. Enable Free Tier Alerts

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply -var alert_email=you@yourdomain.com  # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-an-aws-account/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

Sign-up needs a person, an email, a phone, and a payment card, and I wasn't to create accounts or spend money. Root-user MFA has to be enrolled by the account owner. Both are in `ACCOUNT-CHECKLIST.md`. Everything automatable is Terraform, tested offline.

---

Original project: <https://nextwork.ai/projects/90e42921-e1f4-5c44-8a1f-394b21d79093> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-an-aws-account/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
admin_user = "nextwork-iam-admin"
budgets = [
  "My Zero-Spend Budget",
  "Monthly Cost Budget",
]
created budget: My Zero-Spend Budget 0.01 USD/month
created budget: Monthly Cost Budget 10 USD/month
PASS: zero-spend and monthly budgets exist (['Monthly Cost Budget', 'My Zero-Spend Budget'])
PASS: zero-spend budget limit is $0.01/month
PASS: IAM admin user created
PASS: strong password policy (14+ chars, all classes)
ALL 4 CHECKS PASSED

[exit code 0]
```

