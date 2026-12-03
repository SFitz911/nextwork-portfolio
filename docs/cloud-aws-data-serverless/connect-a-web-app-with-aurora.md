# Connect a Web App with Aurora

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-connect-a-web-app-with-aurora](https://github.com/SFitz911/nextwork-connect-a-web-app-with-aurora) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/921d7b78-ffa4-5e41-a5b5-aed76c78efad) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Connect a Web App with Aurora](https://nextwork.ai/projects/921d7b78-ffa4-5e41-a5b5-aed76c78efad) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Create a web app that runs on EC2 and connect it to Aurora DB.*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I built and tested the PHP web app end to end against MySQL 8 (Aurora-compatible) in Docker: form, insert, render, and injection-safe. I wrote the Aurora and EC2 infrastructure as Terraform and verified it on a local AWS mock. Real Aurora and EC2 weren't deployed (paid).

## Overview

This builds a web app on EC2 (Apache + PHP) that writes form input into an Aurora MySQL database and displays it. I kept the guide's `SamplePage.php` flow and improved two things. The DB credentials come from environment variables instead of a hard-coded file, and inserts use **prepared statements**, so the classic Bobby-Tables injection is stored as harmless text.

**The guide's goals:**

- 🧱 Create an Aurora MySQL Database.
- 🌐 Build and connect a web app.
- 🔗 Connect your database to the web app!!
- ✨ Make magic happen - enter data through your web app, and see the data get stored in your Aurora database.

## Skills & tools

AWS, Terraform, Infrastructure as Code, moto (AWS mock), PHP, Apache, MySQL, Amazon Aurora, Amazon EC2, Docker Compose, SQL injection prevention

## What I built

- `web/html/SamplePage.php`: employee form plus table (VerifyEmployeesTable, AddEmployee, TableExists).
- `web/inc/dbinfo.inc`: reads DB settings from the environment.
- `docker-compose.yml` and `web/Dockerfile`: php:8.3-apache with mysqli, plus MySQL 8.
- `web-e2e.sh`: submits the form, attempts an injection, and checks rows in the DB.
- `main.tf`: Aurora cluster, writer, EC2, and SGs (as in the previous project).

## Steps (following the NextWork guide)

1. Login with your IAM user
2. Launch an EC2 instance for your web app
3. Create an Aurora MySQL Database
4. Create your web app
5. Make your Web App Cool
6. Check that it worked!

## How to run

```bash
docker compose up --build -d && open http://localhost:8088/SamplePage.php   # local app
./web-e2e.sh                                                                # automated test
```
AWS infrastructure (mock): `pip install -r requirements-dev.txt && ./local-test.sh`

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-connect-a-web-app-with-aurora/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && ./web-e2e.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/921d7b78-ffa4-5e41-a5b5-aed76c78efad> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-connect-a-web-app-with-aurora/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && ./web-e2e.sh

Success! The configuration is valid.

Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
cluster_id = "nextwork-aurora"
db_sg = "sg-b1eb96ae3c254d4b7"
ec2_sg = "sg-0147f361a47559a91"
writer_endpoint = "nextwork-aurora.cluster-uzubw92geyfw.us-east-1.rds.amazonaws.com"
PASS: Aurora MySQL cluster created
PASS: cluster has a writer instance
PASS: DB SG admits 3306 only from the EC2 SG
ALL 3 CHECKS PASSED
<tr><td>1</td><td>Ada Lovelace</td><td>London</td></tr>
<tr><td>2</td><td>Robert&#039;); DROP TABLE EMPLOYEES;--</td><td>Bobby Tables Lane</td></tr>
PASS: form submission stored in MySQL and rendered
PASS: SQL-injection attempt stored as plain text (prepared statements), table intact
PASS: 2 rows in the EMPLOYEES table (verified directly in the DB)

[exit code 0]
```

