# Access S3 from a VPC

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-access-s3-from-a-vpc](https://github.com/SFitz911/nextwork-access-s3-from-a-vpc) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/36d7dc8f-3a9f-51ff-91ae-662077ea9920) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Access S3 from a VPC](https://nextwork.ai/projects/36d7dc8f-3a9f-51ff-91ae-662077ea9920) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Get resources in your VPC to interact with S3!*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I wrote the VPC, EC2 instance, S3 bucket with 2 files, and a least-privilege instance profile as Terraform, applied them to a local AWS mock, and simulated the S3 CLI session. No real AWS or EC2 session was run.

## Overview

This gets an EC2 instance inside a VPC talking to Amazon S3. The guide creates IAM access keys and runs `aws configure` on the instance. I deliberately swapped that for an **IAM instance profile** (temporary, auto-rotated credentials scoped to the one bucket), which is AWS best practice and means no long-lived keys exist to leak.

**The guide's goals:**

- ☁️ Set up a VPC with an EC2 instance.
- 🔑 Use access keys to give your EC2 instance the power to use your AWS account.
- 🪣 Interact with Amazon S3... through your EC2 instance!
- Part 1: Build a Virtual Private Cloud
- Part 2: VPC Traffic Flow and Security
- Part 3: Creating a Private Subnet
- Part 4: Launching VPC Resources
- Part 5: Testing VPC Connectivity

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock), Amazon S3, IAM instance profiles, Least privilege, Amazon EC2, AWS CLI

## What I built

- `main.tf`: VPC, public subnet and routing, an S3 bucket with `nextwork-file-1.txt` and `-2.txt`, an IAM role and policy scoped to the bucket, an instance profile, and an EC2 instance.
- `checks.py`: lists the files, runs the `aws s3 cp` equivalent, and verifies the instance profile and policy scope.

## Steps (following the NextWork guide)

1. Set up your VPC and EC2 Instance
2. Connect to Your EC2 Instance
3. Create Access Keys
4. Create an S3 bucket with 2 files
5. Connect to your S3 bucket

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-access-s3-from-a-vpc/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## Notes

- I didn't create access keys on purpose. If you follow the guide's access-key path, never put keys in code or Git, and delete them afterwards.

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/36d7dc8f-3a9f-51ff-91ae-662077ea9920> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-access-s3-from-a-vpc/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 15 added, 0 changed, 0 destroyed.
bucket = "nextwork-vpc-project-142d5289"
instance_id = "i-e5a5b089b3bae7945"
vpc_id = "vpc-77deca0ee4e26d782"
PASS: bucket holds the 2 project files (['nextwork-file-1.txt', 'nextwork-file-2.txt'])
PASS: aws s3 cp upload works
PASS: instance has the S3 instance profile (no static access keys)
PASS: role policy scoped to this bucket only
ALL 4 CHECKS PASSED

[exit code 0]
```

