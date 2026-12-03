# Launching VPC Resources

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-launching-vpc-resources](https://github.com/SFitz911/nextwork-launching-vpc-resources) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8f49d756-9e51-58c0-856a-e71e54f064ab) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Launching VPC Resources](https://nextwork.ai/projects/8f49d756-9e51-58c0-856a-e71e54f064ab) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Ready... Set... Launch!*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I wrote EC2 instances for the public and private subnets, with tiered security groups, as Terraform and applied them to a local AWS mock, where the checks passed. No real instances were launched (no AWS account).

## Overview

Part 4 of the VPC series puts servers into the network: a public EC2 instance and a private one. The private instance's security group only accepts SSH from the public instance's security group. The guide's 'launch your VPC in minutes' step (the VPC wizard) is exactly what this Terraform does in one `apply`.

**The guide's goals:**

- ☁️ An Amazon VPC (amazing!)
- 🥅 A public subnet (woohoo!)
- 🚪 An internet gateway (hot damn!)
- 🚏 A route table (so good!)
- 👮‍♀️ A security group (say whaaat!)
- 📋 A Network ACL, aka Network Access Control List (super cool!)
- 🚷 Create a private subnet (no way!)
- 🚧 Create a private route table (you superstar!)

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock), Amazon EC2, Security group referencing

## What I built

- `main.tf`: the full VPC, plus public and private `aws_instance` resources, a private SG that references the public SG, and an SSH rule.
- `checks.py`: confirms instance placement, that the private instance has no public IP, and that SG-to-SG SSH works as intended.

## Steps (following the NextWork guide)

1. Set up your VPC basics
2. Launch a Public EC2 Instance
3. Launch a Private EC2 Instance
4. Launch your VPC setup in minutes

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-launching-vpc-resources/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/8f49d756-9e51-58c0-856a-e71e54f064ab> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-launching-vpc-resources/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 15 added, 0 changed, 0 destroyed.
igw_id = "igw-428812cf723d98ee5"
private_instance_id = "i-a93e61a6d941a979c"
private_sg_id = "sg-cfee473509edd8dda"
private_subnet_id = "subnet-2cb05271fa3c7d855"
public_instance_id = "i-3633ea1b1303c1696"
public_instance_public_ip = "54.214.42.230"
public_subnet_id = "subnet-3e3ac3ab1ebaba0a0"
vpc_id = "vpc-9636c7e93f1e0dd80"
web_sg_id = "sg-93e76c07649cfb531"
PASS: VPC CIDR is 10.0.0.0/16
PASS: public subnet 10.0.0.0/24 in VPC
PASS: public subnet auto-assigns public IPs
PASS: IGW attached to VPC
PASS: public subnet has its own route table
PASS: default route 0.0.0.0/0 -> IGW
PASS: SG allows HTTP 80 from anywhere
PASS: custom NACL associated with public subnet
PASS: private subnet 10.0.1.0/24 does not auto-assign public IPs
PASS: private route table has NO internet route
PASS: private NACL only admits the public subnet
PASS: public instance in public subnet
PASS: private instance in private subnet
PASS: private instance has no public IP
PASS: private SG allows SSH only from the public SG
ALL 15 CHECKS PASSED

[exit code 0]
```

