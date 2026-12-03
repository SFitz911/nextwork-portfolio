# VPC Monitoring with Flow Logs

| | |
|---|---|
| **Category** | Cloud & AWS Networking |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-vpc-monitoring-with-flow-logs](https://github.com/SFitz911/nextwork-vpc-monitoring-with-flow-logs) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [VPC Monitoring with Flow Logs](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Who knew VPCs could write diaries too?! Introducing Flow Logs.*

**Category:** Learning › Cloud & AWS Networking  
**Status:** 🟡 Partially completed. I wrote the peered VPCs plus a flow log, CloudWatch log group, and least-privilege IAM role and policy as Terraform, applied them to a local AWS mock, and checked them. I also built a flow-log analyzer and tested it on sample records. Real traffic logs weren't captured (no AWS account).

## Overview

This turns on VPC Flow Logs, the VPC's 'diary' of accepted and rejected connections, and analyzes them. The guide creates a CloudWatch log group, an IAM role the flow-logs service can assume, and a flow log on VPC 1. Then it generates traffic over the peering link and queries the logs with Logs Insights.

**The guide's goals:**

- ☁️ An Amazon VPC (super cool!)
- 💻 EC2 instances in your public and private subnets (huuuuuuuge!)
- 🧪 Connectivity tests to validate your VPC set up (let's GO!)
- 🌉 Peering connections to bridge two VPCs together (that's 200 IQ!)
- 📊 Checking the source of traffic coming into your VPC,
- 📊 Analysing how much data is being transferred in your network, and
- 📊 Identifying traffic that's been blocked by your security settings.
- Let resources in our network talk to each other + resources outside our VPC

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock), VPC Flow Logs, CloudWatch Logs, IAM roles & policies, Log analysis, Python

## What I built

- `main.tf`: the peering setup, plus a CloudWatch log group, an IAM role with a trust policy for `vpc-flow-logs.amazonaws.com`, an inline policy scoped to that one log group, and `aws_flow_log` (ALL traffic).
- `analyze_flow_logs.py`: parses v2 flow-log records and reports top talkers, rejected traffic by port, and accepted ICMP from the peer VPC (the Logs Insights questions from the guide).
- `sample-flow-logs.txt`: realistic sample records (documentation IP ranges) for testing the analyzer.

## Steps (following the NextWork guide)

1. Set up your VPCs in Minutes
2. Launch EC2 Instances
3. Set Up Flow Logs
4. Set Up A Flow Log IAM Policy and Role
5. Test VPC Peering
6. Create a Peering Connection and Configure Route Tables
7. Analyze Flow Logs

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-vpc-monitoring-with-flow-logs/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-vpc-monitoring-with-flow-logs/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 19 added, 0 changed, 0 destroyed.
flow_log_id = "fl-90c76c86528c0876c"
instance_private_ips = {
  "1" = "10.1.0.4"
  "2" = "10.2.0.4"
}
log_group = "NextWorkVPCFlowLogsGroup"
peering_id = "pcx-a340e5719b75c9141"
subnet_ids = {
  "1" = "subnet-f58f1a8f7b4a1b3a2"
  "2" = "subnet-68c1e01346e68f41b"
}
vpc_ids = {
  "1" = "vpc-d3ea597fccff7e2d8"
  "2" = "vpc-85ac96c94915dbc49"
}
PASS: peering connection is active (active)
PASS: peering links VPC 1 and VPC 2
PASS: VPC 1 routes 10.2.0.0/16 via the peering connection
PASS: VPC 2 routes 10.1.0.0/16 via the peering connection
PASS: instance 1 IP is inside VPC 1
PASS: instance 2 IP is inside VPC 2
PASS: flow log captures ALL traffic for VPC 1
PASS: flow log delivers to the CloudWatch log group (arn:aws:logs:us-east-1:123456789012:log-group:NextWorkVPCFlowLogsGroup)
PASS: IAM policy scoped to the flow-log group only
PASS: analyzer parses sample records (NODATA skipped) (8)
PASS: analyzer finds 3 rejected probes (RDP/telnet) ([(('TCP', '3389'), 2), (('TCP', '23'), 1)])
PASS: analyzer sees accepted ICMP from the peer VPC
ALL 12 CHECKS PASSED

[exit code 0]
```

