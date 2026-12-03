# Website Delivery with CloudFront

| | |
|---|---|
| **Category** | Cloud & AWS Data & Serverless |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-website-delivery-with-cloudfront](https://github.com/SFitz911/nextwork-website-delivery-with-cloudfront) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Website Delivery with CloudFront](https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Learn why Content Delivery Networks (CDNs) exist with Amazon CloudFront!*

**Category:** Learning › Cloud & AWS Data & Serverless  
**Status:** 🟡 Partially completed. I wrote a private S3 bucket, CloudFront with Origin Access Control, and a distribution-scoped bucket policy as Terraform, applied them to a local AWS mock, and checked them. I adapted the secret mission's performance comparison into a local origin-vs-edge-cache benchmark. Not deployed to real AWS.

## Overview

Part 1 of the three-tier series is the presentation tier. The website files live in an S3 bucket that stays **private**. CloudFront, AWS's CDN, caches them at edge locations around the world and is the only thing allowed to read the bucket, through Origin Access Control (OAC) and a bucket policy scoped to the distribution's ARN.

**The guide's goals:**

- 🪣 Create a storage space in S3 for your website's files.
- 🌐 Set up CloudFront to distribute your website globally.
- 🔑 Manage permissions for both S3 and CloudFront.
- 💎 Compare different methods for hosting your website and analyze their performance.
- PART TWO (Logic Tier): APIs with Lambda + API Gateway
- PART THREE (Data Tier): Fetch Data with AWS Lambda
- PART FOUR (putting all three layers together): Build a Three-Tier Web App
- Part 1: You are here!

## Skills & tools

AWS, Serverless, Terraform, Infrastructure as Code, moto (AWS mock), Amazon S3, Amazon CloudFront, CDNs & caching, Origin Access Control, Bucket policies, HTTPS, HTML/CSS/JS

## What I built

- `site/`: the static website (HTML, CSS, JS).
- `main.tf`: S3 bucket with public access blocked, object uploads with content types, an OAC, a CloudFront distribution (HTTPS redirect, default root object), and a bucket policy limited to the distribution.
- `perf_compare.py`: secret mission. It benchmarks a slow 'origin' against a caching 'edge' and shows `X-Cache: Hit/Miss` behavior.

## Steps (following the NextWork guide)

1. Set Up an S3 Bucket
2. Upload Website Files
3. Set Up a CloudFront Distribution
4. Verify your CloudFront Distribution
5. Update your CloudFront settings
6. Update your S3 bucket's settings

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

CDN benchmark: `python3 perf_compare.py`

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-website-delivery-with-cloudfront/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && python3 perf_compare.py
```

## What isn't done, and why

I built the infrastructure as Terraform and applied it to a local [moto](https://github.com/getmoto/moto) mock of the AWS APIs, with boto3 checks confirming each resource. I didn't create a real AWS account or spend money, so console-only steps and anything that needs real running instances or network traffic (SSH, ping, live traffic) weren't run. To finish on real AWS, run `terraform apply` with your own credentials.

---

Original project: <https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-website-delivery-with-cloudfront/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh && python3 perf_compare.py

Success! The configuration is valid.

Apply complete! Resources: 10 added, 0 changed, 0 destroyed.
bucket = "nextwork-three-tier-167e7607"
cdn_domain = "pyrpor86x7lu5.cloudfront.net"
distribution_arn = "arn:aws:cloudfront::123456789012:distribution/YQGOH8Q6UU7VH"
distribution_id = "YQGOH8Q6UU7VH"
PASS: CloudFront serves index.html by default
PASS: viewers are redirected to HTTPS
PASS: origin is the S3 bucket via OAC
PASS: bucket blocks all public access
PASS: bucket policy: only this distribution may GetObject
PASS: website files uploaded (['config.js', 'index.html', 'script.js', 'style.css'])
ALL 6 CHECKS PASSED
origin direct: 55.4 ms/request   via cache: 7.0 ms/request   speed-up: 8.0x
PASS: cached edge beats the origin on repeat requests

[exit code 0]
```

