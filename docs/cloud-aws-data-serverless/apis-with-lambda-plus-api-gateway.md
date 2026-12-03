# APIs with Lambda + API Gateway

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-apis-with-lambda-plus-api-gateway](https://github.com/SFitz911/nextwork-apis-with-lambda-plus-api-gateway) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [APIs with Lambda + API Gateway](https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Learn to build a serverless API using AWS Lambda and API Gateway!*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I wrote the REST API (API Gateway → Lambda proxy → DynamoDB) as Terraform and verified it on a local AWS mock. I tested the handler, exercised the API through a local proxy server with curl, and wrote OpenAPI JSON docs (secret mission). Not deployed to real AWS.

## Overview

Part 2 of the three-tier series is the logic tier. A Node.js Lambda handles `GET /users?userId=…`, and API Gateway exposes it as a REST API through a Lambda proxy integration. For the secret mission, the API is documented in JSON (OpenAPI 3).

**The guide's goals:**

- ⚙️ Develop a serverless Lambda function.
- 🚪 Configure an API with API Gateway.
- 🔌 Connect Lambda with API Gateway.
- 💎 Write JSON documentation for your API.
- PART ONE (Presentation Tier): Website Delivery with CloudFront
- PART THREE (Data Tier): Fetch Data with AWS Lambda
- PART FOUR (putting all three layers together): Build a Three-Tier Web App
- Part 1: Website Delivery with CloudFront

## Skills & tools

AWS, Serverless, Terraform, Infrastructure as Code, moto (AWS mock), AWS Lambda, Amazon API Gateway, REST APIs, Lambda proxy integration, OpenAPI, Node.js, CORS

## What I built

- `lambda/index.mjs`: handler returning 200, 404, or 400 with CORS headers.
- `main.tf`: REST API `UserRequestAPI`, `/users` GET, `AWS_PROXY` integration, invoke permission, deployment, and `prod` stage, plus the Lambda and DynamoDB.
- `openapi.json`: API documentation (parameters, response schemas, errors).
- `local-api.mjs`: a tiny local API Gateway emulator for curl testing.

## Steps (following the NextWork guide)

1. Create a Lambda Function
2. Set up API Gateway
3. Set up an API Resource
4. Set up an API Method
5. Deploy your API

## How to run

```bash
(cd lambda && npm install) && pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

Local API: `AWS_ENDPOINT_URL=<mock> node local-api.mjs` then `curl 'localhost:3000/users?userId=1'`

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-apis-with-lambda-plus-api-gateway/blob/main/docs/verification.txt).

```bash
(cd lambda && npm install --silent --no-audit --no-fund >/dev/null) && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials. API Gateway's real HTTPS endpoint isn't available on the mock, so `local-api.mjs` emulates the Lambda proxy integration for local requests.

---

Original project: <https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-apis-with-lambda-plus-api-gateway/blob/main/docs/verification.txt):

```text
$ (cd lambda && npm install --silent --no-audit --no-fund >/dev/null) && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh

Success! The configuration is valid.

Apply complete! Resources: 12 added, 0 changed, 0 destroyed.
api_id = "4h3icirzbj"
function_name = "RetrieveUserData"
invoke_url = "https://4h3icirzbj.execute-api.us-east-1.amazonaws.com/prod/users"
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
PASS: OpenAPI doc describes GET /users with 200/400/404
PASS: curl through the local API -> Lambda -> DynamoDB ({"userId":"1","name":"Test User","email":"test@example.com"})
ALL 8 CHECKS PASSED

[exit code 0]
```

