# Load Data into DynamoDB

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-load-data-into-dynamodb](https://github.com/SFitz911/nextwork-load-data-into-dynamodb) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8bd82466-f5ee-569e-9125-2c4c6ce7a07f) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Load Data into DynamoDB](https://nextwork.ai/projects/8bd82466-f5ee-569e-9125-2c4c6ce7a07f) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Let's learn about non-relational databases with Amazon DynamoDB!*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I wrote the four tables as Terraform, applied them to a local AWS mock, then batch-loaded the sample data, scanned it, and edited it with boto3, and the checks passed. Not deployed to real AWS.

## Overview

This project introduces non-relational data with Amazon DynamoDB. You create tables keyed by partition (and sort) keys, bulk-load JSON with `batch-write-item` from CloudShell, and edit items. The flexible schema means items in the same table can have different attributes.

**The guide's goals:**

- 🌟 Create a table with Amazon DynamoDB
- ⬆️ Upload data into DynamoDB using AWS CloudShell
- 🔧 Edit data in your DynamoDB tables

## Skills & tools

AWS, Terraform, Infrastructure as Code, moto (AWS mock), Amazon DynamoDB, NoSQL data modeling, Partition & sort keys, batch-write-item, AWS CLI, boto3, Python

## What I built

- `main.tf`: ContentCatalog (Id), Forum (Name), Post (ForumName+Subject), and Comment (Id+CommentDateTime, plus a PostedBy GSI). On-demand billing.
- `data/*.json`: sample items in DynamoDB's batch-write format.
- `load_data.py`: the boto3 version of the CloudShell `batch-write-item` loop. `cli-commands.sh` has the original AWS CLI commands.
- `checks.py`: confirms load counts, scans, and an item edit.

## Steps (following the NextWork guide)

1. Login with your IAM user
2. Create your first DynamoDB table
3. Create DynamoDB tables with AWS CloudShell
4. Load Data into Your Tables

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-load-data-into-dynamodb/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/8bd82466-f5ee-569e-9125-2c4c6ce7a07f> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-load-data-into-dynamodb/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.
tables = [
  "ContentCatalog",
  "Forum",
  "Post",
  "Comment",
]
PASS: batch-write loaded all 4 tables ({'Comment': 3, 'ContentCatalog': 5, 'Forum': 2, 'Post': 3})
PASS: Comment scan returns 3 items
PASS: ContentCatalog scan returns 5 items
PASS: Forum scan returns 2 items
PASS: Post scan returns 3 items
PASS: item edit persisted (flexible schema: new attribute added)
ALL 6 CHECKS PASSED

[exit code 0]
```

