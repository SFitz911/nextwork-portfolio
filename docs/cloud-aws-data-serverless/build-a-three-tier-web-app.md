# Build a Three-Tier Web App

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-three-tier-web-app](https://github.com/SFitz911/nextwork-build-a-three-tier-web-app) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Three-Tier Web App](https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a scalable web app with S3, CloudFront, Lambda, API Gateway, and DynamoDB.*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I wrote all three tiers as one Terraform stack (S3 + CloudFront, API Gateway + Lambda, DynamoDB) and applied it to a local AWS mock. The frontend's fetch → API → Lambda → DynamoDB path passed end to end through a local API emulator. Not deployed to real AWS.

## Overview

The capstone of the series wires all three tiers together. A static site (S3 + CloudFront) calls a REST API (API Gateway + Lambda) that reads user data from DynamoDB. The guide's big debugging lesson is **CORS**: the browser blocks the API response unless Lambda returns `Access-Control-Allow-Origin`. Here that's handled in the handler, with `ALLOWED_ORIGIN` configurable.

**The guide's goals:**

- Presentation Tier: Website Delivery with CloudFront
- Logic Tier: APIs with Lambda + API Gateway
- Data Tier: Fetch Data with AWS Lambda
- 🪣 Create a storage bucket for your website's files with S3.
- 🌎 Distribute your content globally with CloudFront.
- ⚙️ Build the brains of your application using serverless functions with Lambda.
- 🚪 Create an API to handle user requests with API Gateway.
- 💾 Store and retrieve user data with DynamoDB.

## Skills & tools

AWS, Serverless, Terraform, Infrastructure as Code, moto (AWS mock), Three-tier architecture, Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, CORS, JavaScript, Node.js

## What I built

- `site/`: the frontend (form → `fetchUser()` → renders JSON or the error).
- `lambda/index.mjs`: the logic tier with CORS headers.
- `main.tf`: one stack with all tiers (bucket, OAC, distribution, REST API, Lambda, least-privilege role, UserData table).
- `e2e.mjs`: drives the real frontend function against the local API emulator and the mocked DynamoDB.

## Steps (following the NextWork guide)

1. Set Up the Presentation Tier
2. Set Up the Logic Tier
3. Set Up the Data Tier
4. Integrate the Tiers
5. Validate a Fully Functioning Web App

## How to run

```bash
(cd lambda && npm install) && pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

After a real deploy, set `site/config.js` → `window.API_URL = "<invoke_url>"` and re-upload.

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-three-tier-web-app/blob/main/docs/verification.txt).

```bash
(cd lambda && npm install --silent --no-audit --no-fund >/dev/null) && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials. The frontend-to-API path was tested through a local API Gateway emulator, since the mock has no public HTTPS endpoints.

---

Original project: <https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-three-tier-web-app/blob/main/docs/verification.txt):

```text
$ (cd lambda && npm install --silent --no-audit --no-fund >/dev/null) && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 22 added, 0 changed, 0 destroyed.
api_id = "sfmq8ajlnk"
bucket = "nextwork-three-tier-3506c715"
cdn_domain = "tl1feytqudzvm.cloudfront.net"
distribution_arn = "arn:aws:cloudfront::123456789012:distribution/G3I5EPRGO7IVL"
distribution_id = "G3I5EPRGO7IVL"
function_name = "RetrieveUserData"
invoke_url = "https://sfmq8ajlnk.execute-api.us-east-1.amazonaws.com/prod/users"
role_name = "RetrieveUserData-role"
table_arn = "arn:aws:dynamodb:us-east-1:123456789012:table/UserData"
PASS: Lambda deployed with nodejs20.x runtime
PASS: inline policy: only dynamodb:GetItem on the UserData table
PASS: GET /users?userId=1 -> 200 {"userId":"1","name":"Test User","email":"test@example.com"}
PASS: unknown user -> 404
PASS: missing userId -> 400

PASS: Node.js handler tests pass against the mocked DynamoDB
PASS: API has /users resource with GET
PASS: GET /users uses Lambda proxy integration
PASS: deployed to the prod stage
PASS: CloudFront serves index.html by default
PASS: viewers are redirected to HTTPS
PASS: origin is the S3 bucket via OAC
PASS: bucket blocks all public access
PASS: bucket policy: only this distribution may GetObject
PASS: website files uploaded (['config.js', 'index.html', 'script.js', 'style.css'])
local API on http://localhost:3918/users
PASS: frontend fetchUser('1') -> {"userId":"1","name":"Test User","email":"test@example.com"}
PASS: frontend surfaces the API's 404 message

PASS: end-to-end: frontend -> API -> Lambda -> DynamoDB
ALL 13 CHECKS PASSED

[exit code 0]
```

