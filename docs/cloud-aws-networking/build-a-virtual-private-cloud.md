# Build a Virtual Private Cloud

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-virtual-private-cloud](https://github.com/SFitz911/nextwork-build-a-virtual-private-cloud) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/7f907ac7-2473-5c15-a8be-edb36581cdba) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Virtual Private Cloud](https://nextwork.ai/projects/7f907ac7-2473-5c15-a8be-edb36581cdba) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Let's learn the networking backbone of AWS - Amazon VPC!*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I wrote the VPC, public subnet, and internet gateway as Terraform and applied it to a local AWS mock (moto), where the checks passed. Not deployed to a real AWS account.

## Overview

Part 1 of the Amazon VPC series. In the console, the guide creates a VPC (10.0.0.0/16), a public subnet (10.0.0.0/24) with auto-assigned public IPs, and an internet gateway attached to the VPC. I reproduced those steps as Infrastructure as Code.

**The guide's goals:**

- ☁️ Create an Amazon VPC.
- 🥅 Create a public subnet.
- 🚪 Create an internet gateway.
- Part 1: You are here!
- Part 2: VPC Traffic Flow and Security
- Part 3: Creating a Private Subnet
- Part 4: Launching VPC Resources
- Part 5: Testing VPC Connectivity

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock)

## What I built

- `main.tf`: VPC, public subnet, internet gateway.
- `providers.tf`: AWS provider that can target real AWS or a local moto endpoint.
- `checks.py`: boto3 assertions (CIDRs, auto-assigned public IP, IGW attachment).
- `local-test.sh`: one-command offline apply → check → destroy.

## Steps (following the NextWork guide)

1. Create a VPC
2. Create Subnets
3. Create an internet gateway

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-virtual-private-cloud/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## Notes

- Secret mission topics: VPC vs. subnet vs. AZ, and why /16 and /24.
- A subnet only becomes truly *public* once a route table sends 0.0.0.0/0 to the IGW. That's Part 2.

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/7f907ac7-2473-5c15-a8be-edb36581cdba> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-virtual-private-cloud/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
igw_id = "igw-01b91f2a1c27f6620"
public_subnet_id = "subnet-70456dc811b3eff3c"
vpc_id = "vpc-cd56e8244510292d8"
PASS: VPC CIDR is 10.0.0.0/16
PASS: public subnet 10.0.0.0/24 in VPC
PASS: public subnet auto-assigns public IPs
PASS: IGW attached to VPC
ALL 4 CHECKS PASSED

[exit code 0]
```

