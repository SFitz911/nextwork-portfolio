# Create Kubernetes Manifests

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-create-kubernetes-manifests](https://github.com/SFitz911/nextwork-create-kubernetes-manifests) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Create Kubernetes Manifests](https://nextwork.ai/projects/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Introducing the key to Kubernetes deployments - manifest files!*

**Category:** Learning › System Design & Kubernetes  
**Status:** 🟡 Partially completed. I wrote and annotated the Deployment and Service manifests (secret mission), validated them with kubeconform, and server-side dry-ran them against a real local cluster. The EKS and ECR steps aren't applied (no AWS account).

## Overview

Project 3 of the series covers manifest files, the declarative contract that tells Kubernetes what to run (the Deployment) and how to reach it (the Service). Both manifests are commented line by line for the secret mission. I added production-minded extras: probes and resource requests and limits.

**The guide's goals:**

- 🛫 Set up a Deployment manifest that tells Kubernetes how to deploy your backend.
- 🚚 Set up a Service manifest that tells Kubernetes how to expose your backend to your users.
- 💎 (Secret Mission) Dive into the details of your manifest files and discover new learnings!
- Part 1: Launch a Kubernetes Cluster
- Part 2: Set Up Kubernetes Deployment

## Skills & tools

Kubernetes manifests, Deployments, Services (NodePort), Labels & selectors, Probes, Resource limits, kubeconform, YAML

## What I built

- `flask-deployment.yaml`: 3 replicas, label selector, container port 8080, readiness and liveness probes, resources, and annotations explaining each field.
- `flask-service.yaml`: NodePort Service that selects the backend pods.
- `validate.sh`: kubeconform schema validation in strict mode, plus `kubectl apply --dry-run=server` against the local kind cluster.

## Steps (following the NextWork guide)

1. Set up EC2 and EKS
2. Pull the Code for your Backend
3. Build a Container Image for Your Backend
4. Push Your Container Image to Amazon ECR
5. Set Up Your App for Deployment
6. Create your Service Manifest

## How to run

```bash
./validate.sh
# On EKS: replace IMAGE_PLACEHOLDER with your ECR image URI, then
kubectl apply -f flask-deployment.yaml -f flask-service.yaml
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-create-kubernetes-manifests/blob/main/docs/verification.txt).

```bash
./ensure-cluster.sh && ./validate.sh
```

## What isn't done, and why

This guide runs on a paid AWS account: an EC2 control instance, EKS, CloudFormation, IAM access entries, and ECR. I didn't create an AWS account or spend money. I ran the Kubernetes parts on a local multi-node [kind](https://kind.sigs.k8s.io/) cluster instead, and included the AWS-side configuration (eksctl ClusterConfig and CLI commands) unapplied. To finish it on AWS, run `eksctl create cluster -f eksctl-cluster.yaml` with your own account.

---

Original project: <https://nextwork.ai/projects/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-create-kubernetes-manifests/blob/main/docs/verification.txt):

```text
$ ./ensure-cluster.sh && ./validate.sh

Summary: 2 resources found in 2 files - Valid: 2, Invalid: 0, Errors: 0, Skipped: 0
deployment.apps/nextwork-flask-backend created (server dry run)
service/nextwork-flask-backend created (server dry run)
PASS: manifests valid
Set kubectl context to "kind-nextwork-eks-cluster"

[exit code 0]
```

