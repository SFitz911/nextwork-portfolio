# Set Up Kubernetes Deployment

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-set-up-kubernetes-deployment](https://github.com/SFitz911/nextwork-set-up-kubernetes-deployment) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/ca1e2f05-dd07-5e77-b83c-1e6a6516944c) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up Kubernetes Deployment](https://nextwork.ai/projects/ca1e2f05-dd07-5e77-b83c-1e6a6516944c) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Prepare an app's backend for deployment with Kubernetes!*

**Category:** Learning › System Design & Kubernetes  
**Status:** 🟡 Partially completed. I wrote and containerized the backend, and pushed the image to a local OCI registry standing in for Amazon ECR. The real ECR and EKS steps aren't applied (no AWS account).

## Overview

Project 2 of the Kubernetes x AWS series: get a backend ready to deploy. The backend is a Flask + flask-restx API that searches Hacker News for a topic. I built it into a hardened container image (non-root, pinned deps), tested it, and pushed it to a registry, using a local `registry:2` container in place of Amazon ECR.

**The guide's goals:**

- 📥 Clone a backend application from GitHub.
- 💿 Build a Docker image of the backend.
- 🗃️ Push your image to an Amazon ECR repository.
- 🤯 Troubleshoot installation and configuration errors - as a PRO student, get ready to face errors head-on and push your skills to the next level.
- 💎 (Secret Mission) Dive into the backend code on GitHub.
- Part 1: Launch a Kubernetes Cluster

## Skills & tools

Docker, Container images, Container registries, Amazon ECR (CLI), Flask, flask-restx, Python, Kubernetes prep

## What I built

- `backend/`: Flask + flask-restx API with `GET /contents/<topic>` (Hacker News search through the Algolia API) and `GET /healthz`.
- `backend/Dockerfile`: Python 3.12 alpine image that runs as a non-root user.
- `push-image.sh`: build, tag, and push to a local registry at `localhost:5050`, mirroring the `docker tag` and `docker push` flow from ECR.
- `ecr-commands.md`: the exact AWS commands for real ECR (create repository with scan-on-push, log in, tag, push).

## Steps (following the NextWork guide)

1. Set up EC2 and EKS
2. Pull the Code for your Backend
3. Build a Container Image for Your Backend
4. Push Your Container Image to Amazon ECR

## How to run

```bash
./push-image.sh                # builds, runs a smoke test, pushes to localhost:5050
```
See `ecr-commands.md` for the Amazon ECR equivalent.

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-kubernetes-deployment/blob/main/docs/verification.txt).

```bash
./push-image.sh
```

## What isn't done, and why

This guide runs on a paid AWS account: an EC2 control instance, EKS, CloudFormation, IAM access entries, and ECR. I didn't create an AWS account or spend money. I ran the Kubernetes parts on a local multi-node [kind](https://kind.sigs.k8s.io/) cluster instead, and included the AWS-side configuration (eksctl ClusterConfig and CLI commands) unapplied. To finish it on AWS, run `eksctl create cluster -f eksctl-cluster.yaml` with your own account. I also wrote my own version of the guide's Flask backend (same `/contents/<topic>` Hacker News search API) instead of copying the team member's repo.

---

Original project: <https://nextwork.ai/projects/ca1e2f05-dd07-5e77-b83c-1e6a6516944c> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-kubernetes-deployment/blob/main/docs/verification.txt):

```text
$ ./push-image.sh

sha256:c005e11d662f6e7747ef3789b476dbdd7832045c82b09dc474f3501c69954a64
Smoke test:
{"status": "ok"}

GET /contents/kubernetes -> 20 stories
localhost:5050/nextwork-flask-backend:latest
Registry catalog:
{"repositories":["nextwork-flask-backend"]}

{"name":"nextwork-flask-backend","tags":["latest"]}

PASS: image built, tested and pushed
Unable to find image 'registry:2' locally
2: Pulling from library/registry
44cf07d57ee4: Pulling fs layer
bbbdd6c6894b: Pulling fs layer
8e82f80af0de: Pulling fs layer
3493bf46cdec: Pulling fs layer
6d464ea18732: Pulling fs layer
3493bf46cdec: Waiting
6d464ea18732: Waiting
bbbdd6c6894b: Verifying Checksum
bbbdd6c6894b: Download complete
44cf07d57ee4: Verifying Checksum
44cf07d57ee4: Download complete
8e82f80af0de: Verifying Checksum
8e82f80af0de: Download complete
3493bf46cdec: Verifying Checksum
3493bf46cdec: Download complete
6d464ea18732: Verifying Checksum
6d464ea18732: Download complete
44cf07d57ee4: Pull complete
bbbdd6c6894b: Pull complete
8e82f80af0de: Pull complete
3493bf46cdec: Pull complete
6d464ea18732: Pull complete
Digest: sha256:a3d8aaa63ed8681a604f1dea0aa03f100d5895b6a58ace528858a7b332415373
Status: Downloaded newer image for registry:2

[exit code 0]
```

