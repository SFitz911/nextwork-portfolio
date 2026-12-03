# VPC Endpoints

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-vpc-endpoints](https://github.com/SFitz911/nextwork-vpc-endpoints) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/749fab76-0a0b-5822-9b31-c7863050c9bd) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [VPC Endpoints](https://nextwork.ai/projects/749fab76-0a0b-5822-9b31-c7863050c9bd) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Connect your VPC to other AWS services directly, no internet needed!*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I wrote the S3 gateway VPC endpoint and an endpoint-only bucket policy as Terraform, applied them to a local AWS mock, and verified them. The moto mock doesn't evaluate `aws:sourceVpce` conditions, so the real allow/deny behavior wasn't exercised. Not deployed to real AWS.

## Overview

This adds a **gateway VPC endpoint** so the instance reaches S3 over AWS's private network instead of the internet. It then locks the bucket with a policy that denies every request not arriving through that endpoint (`aws:sourceVpce`). The guide shows that this blocks even the console and your laptop.

**The guide's goals:**

- 🚪 Use VPC endpoints to directly access your S3 bucket from your VPC.
- 🔐 Test your endpoint setup using an S3 security tool called bucket policies!
- Part 1: Build a Virtual Private Cloud
- Part 2: VPC Traffic Flow and Security
- Part 3: Creating a Private Subnet
- Part 4: Launching VPC Resources
- Part 5: Testing VPC Connectivity
- Part 6: VPC Peering

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock), VPC endpoints, S3 bucket policies, IAM conditions, Amazon S3

## What I built

- `main.tf`: the access-S3 setup, plus `aws_vpc_endpoint` (Gateway, S3) on the public route table and an `aws_s3_bucket_policy` that denies unless `aws:sourceVpce` matches.
- `checks.py`: verifies the endpoint type and service, the route-table attachment, and the policy condition.

## Steps (following the NextWork guide)

1. Set up your Architecture
2. Connect to Your EC2 Instance
3. Create Access Keys
4. Connect to your S3 bucket
5. Create an endpoint
6. Create a super secure bucket policy
7. Access your S3 bucket again!
8. Access your S3 bucket (one last time)!

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-vpc-endpoints/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/749fab76-0a0b-5822-9b31-c7863050c9bd> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-vpc-endpoints/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 17 added, 0 changed, 0 destroyed.
bucket = "nextwork-vpc-project-579cab60"
endpoint_id = "vpce-f9e87798bca462a87"
instance_id = "i-06dde682e647a37ec"
vpc_id = "vpc-94f3746fcac123d9b"
PASS: bucket holds the 2 project files (['nextwork-file-1.txt', 'nextwork-file-2.txt'])
PASS: PutObject from outside the endpoint is denied by the bucket policy (moto enforced it: 403)
PASS: instance has the S3 instance profile (no static access keys)
PASS: role policy scoped to this bucket only
PASS: S3 gateway endpoint in the VPC
PASS: endpoint attached to the public route table
PASS: bucket policy denies all access not via the endpoint
PASS: bucket still holds the 2 project files
ALL 8 CHECKS PASSED

[exit code 0]
```

