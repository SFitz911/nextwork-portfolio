# Aurora Database with EC2

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-aurora-database-with-ec2](https://github.com/SFitz911/nextwork-aurora-database-with-ec2) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/cee72c3a-f285-55a6-8217-3cee4023a3bf) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Aurora Database with EC2](https://nextwork.ai/projects/cee72c3a-f285-55a6-8217-3cee4023a3bf) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Create an Amazon Aurora DB and connect it with Amazon EC2!*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I wrote the Aurora MySQL cluster, writer instance, EC2 client, and SG-to-SG access as Terraform and verified them on a local AWS mock. I tested the EC2-to-database connection with real MySQL 8 containers on a private Docker network. Real Aurora wasn't created (it's paid).

## Overview

This creates a relational database (Amazon Aurora, MySQL-compatible) and connects to it from an EC2 instance using the `mysql` client. The guide's key security point is that the database's security group only accepts port 3306 from the EC2 instance's security group, never from the internet.

## Skills & tools

AWS, Terraform, Infrastructure as Code, moto (AWS mock), Amazon Aurora, Amazon RDS, MySQL, Amazon EC2, Security groups, Docker, SQL

## What I built

- `main.tf`: Aurora MySQL cluster (database `sample`), a writer instance, an EC2 client, and two security groups chained 3306 ← EC2 SG. The password comes from a sensitive variable and is never hard-coded.
- `mysql-connect-test.sh`: real MySQL 8 'database' and client containers on an isolated network. It connects, creates `EMPLOYEES`, inserts rows, and reads them back.
- `checks.py`: verifies the cluster, writer, and SG rule on the mock.

## Steps (following the NextWork guide)

1. Login with your IAM user
2. Create an Aurora MySQL Database
3. Launch an EC2 instance
4. Create your Aurora Database

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

Real MySQL connection test (Docker): `./mysql-connect-test.sh`

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-aurora-database-with-ec2/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && ./mysql-connect-test.sh
```

## Notes

- The guide hard-codes the DB password in `dbinfo.inc`. Here it's a sensitive Terraform variable (local default only), and the local test generates a throwaway password. In production, use AWS Secrets Manager.

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/cee72c3a-f285-55a6-8217-3cee4023a3bf> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-aurora-database-with-ec2/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && ./mysql-connect-test.sh

Success! The configuration is valid.

Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
cluster_id = "nextwork-aurora"
db_sg = "sg-90a1ed8d7097ac629"
ec2_sg = "sg-94eda788e27288b01"
writer_endpoint = "nextwork-aurora.cluster-mc83rcn5am9g.us-east-1.rds.amazonaws.com"
PASS: Aurora MySQL cluster created
PASS: cluster has a writer instance
PASS: DB SG admits 3306 only from the EC2 SG
ALL 3 CHECKS PASSED
From the 'EC2' client container:
mysql_version
8.0.46
Database
information_schema
performance_schema
sample
ID	NAME	ADDRESS
1	Ada Lovelace	London
2	Grace Hopper	Arlington
PASS: connected over the network, created table, inserted + read 2 rows
Unable to find image 'mysql:8.0' locally
8.0: Pulling from library/mysql
edf85873f64e: Pulling fs layer
6ef6c7b50a93: Pulling fs layer
e3e5d1ac74c1: Pulling fs layer
0d74d296605b: Pulling fs layer
297d04cfe470: Pulling fs layer
4c8a3e0d4e4b: Pulling fs layer
a63160a5eda1: Pulling fs layer
0d74d296605b: Waiting
7534d1db9f8d: Pulling fs layer
297d04cfe470: Waiting
4c8a3e0d4e4b: Waiting
a63160a5eda1: Waiting
49ec2dab01d9: Pulling fs layer
7534d1db9f8d: Waiting
49ec2dab01d9: Waiting
ab24264a27e9: Pulling fs layer
96d30d9fbee8: Pulling fs layer
ab24264a27e9: Waiting
96d30d9fbee8: Waiting
6ef6c7b50a93: Verifying Checksum
6ef6c7b50a93: Download complete
e3e5d1ac74c1: Verifying Checksum
e3e5d1ac74c1: Download complete
297d04cfe470: Verifying Checksum
297d04cfe470: Download complete
0d74d296605b: Verifying Checksum
0d74d296605b: Download complete
4c8a3e0d4e4b: Download complete
7534d1db9f8d: Download complete
edf85873f64e: Download complete
ab24264a27e9: Verifying Checksum
ab24264a27e9: Download complete
96d30d9fbee8: Verifying Checksum
96d30d9fbee8: Download complete
a63160a5eda1: Verifying Checksum
a63160a5eda1: Download complete
49ec2dab01d9: Download complete
edf85873f64e: Pull complete
6ef6c7b50a93: Pull complete
e3e5d1ac74c1: Pull complete
0d74d296605b: Pull complete
297d04cfe470: Pull complete
4c8a3e0d4e4b: Pull complete
a63160a5eda1: Pull complete
7534d1db9f8d: Pull complete
49ec2dab01d9: Pull complete
ab24264a27e9: Pull complete
96d30d9fbee8: Pull complete
Digest: sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e86196dfc07d358ae2b
Status: Downloaded newer image for mysql:8.0

[exit code 0]
```

