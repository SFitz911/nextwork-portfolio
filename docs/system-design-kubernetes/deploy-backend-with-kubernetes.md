# Deploy Backend with Kubernetes

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-deploy-backend-with-kubernetes](https://github.com/SFitz911/nextwork-deploy-backend-with-kubernetes) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/090a4709-f1f4-5d95-ae4d-b8199bf808ed) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Deploy Backend with Kubernetes](https://nextwork.ai/projects/090a4709-f1f4-5d95-ae4d-b8199bf808ed) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Welcome to the final project in our Kubernetes x AWS series!*

**Category:** Learning › System Design & Kubernetes  
**Status:** 🟡 Partially completed. Done end to end on a local multi-node kind cluster: build the image, load it, apply the manifests, reach the backend through its NodePort, and test self-healing. The EKS and ECR equivalents are documented but not applied (no AWS account).

## Overview

This is the series finale: cluster → image → registry → manifests → `kubectl apply` → reach the app. I ran the whole pipeline locally. The secret mission (verify the deployment) was done from the CLI: rollout status, pods spread across nodes, and a live request through the NodePort.

**The guide's goals:**

- Deploy an EKS cluster, which is a group of containers that EKS (Elastic Kubernetes Service) will manage.
- Build a container image, which packages up an app's backend code that you want to deploy into a format that Kubernetes can run.
- Set up manifest files, which are instructions that tell Kubernetes how to deploy and run your container image on your EKS cluster.
- 🚢 Set up the backend of an app for deployment.
- ⬇️ Install kubectl.
- 🚀 Deploy the backend on a Kubernetes cluster.
- 💎 (Secret Mission) Track your Kubernetes deployment using EKS.
- Part 1: Launch a Kubernetes Cluster

## Skills & tools

Kubernetes, kubectl apply, Deployments, NodePort Services, kind, Docker, Self-healing, Amazon EKS (concepts)

## What I built

- `backend/`: containerized Flask backend (my re-implementation of the guide's app).
- `k8s/flask-deployment.yaml` and `k8s/flask-service.yaml`: the manifests.
- `deploy.sh`: builds the image, loads it into kind (standing in for an ECR pull), applies the manifests, waits for the rollout, calls `/contents/<topic>` through the Service, deletes a pod to show self-healing, then cleans up.

## Steps (following the NextWork guide)

1. Set up your EKS cluster
2. Pull the Code for your Backend
3. Build a Container Image for Your Backend
4. Push Your Container Image to Amazon ECR
5. Set Up Your App for Deployment
6. Deploy Your Backend Application

## How to run

```bash
./ensure-cluster.sh && ./deploy.sh
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-deploy-backend-with-kubernetes/blob/main/docs/verification.txt).

```bash
./ensure-cluster.sh && ./deploy.sh
```

## What isn't done, and why

This guide runs on a paid AWS account: an EC2 control instance, EKS, CloudFormation, IAM access entries, and ECR. I didn't create an AWS account or spend money. I ran the Kubernetes parts on a local multi-node [kind](https://kind.sigs.k8s.io/) cluster instead, and included the AWS-side configuration (eksctl ClusterConfig and CLI commands) unapplied. To finish it on AWS, run `eksctl create cluster -f eksctl-cluster.yaml` with your own account.

---

Original project: <https://nextwork.ai/projects/090a4709-f1f4-5d95-ae4d-b8199bf808ed> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-deploy-backend-with-kubernetes/blob/main/docs/verification.txt):

```text
$ ./ensure-cluster.sh && ./deploy.sh

sha256:c005e11d662f6e7747ef3789b476dbdd7832045c82b09dc474f3501c69954a64
deployment.apps/nextwork-flask-backend created
service/nextwork-flask-backend created
Waiting for deployment "nextwork-flask-backend" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "nextwork-flask-backend" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "nextwork-flask-backend" rollout to finish: 2 of 3 updated replicas are available...
deployment "nextwork-flask-backend" successfully rolled out
NAME                                     READY   STATUS        RESTARTS   AGE   IP           NODE                           NOMINATED NODE   READINESS GATES
nextwork-flask-backend-b76668fbc-6z9f8   1/1     Terminating   0          26s   10.244.2.2   nextwork-eks-cluster-worker    <none>           <none>
nextwork-flask-backend-b76668fbc-95xb6   1/1     Running       0          5s    10.244.3.3   nextwork-eks-cluster-worker3   <none>           <none>
nextwork-flask-backend-b76668fbc-9lz5v   1/1     Running       0          5s    10.244.1.3   nextwork-eks-cluster-worker2   <none>           <none>
nextwork-flask-backend-b76668fbc-b6nq6   1/1     Running       0          5s    10.244.2.4   nextwork-eks-cluster-worker    <none>           <none>
nextwork-flask-backend-b76668fbc-fns7z   1/1     Terminating   0          19s   10.244.2.3   nextwork-eks-cluster-worker    <none>           <none>
nextwork-flask-backend-b76668fbc-lwjx9   1/1     Terminating   0          26s   10.244.1.2   nextwork-eks-cluster-worker2   <none>           <none>
nextwork-flask-backend-b76668fbc-xmm49   1/1     Terminating   0          26s   10.244.3.2   nextwork-eks-cluster-worker3   <none>           <none>
NAME                     TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
nextwork-flask-backend   NodePort   10.96.111.246   <none>        8080:31373/TCP   6s
Calling the backend through NodePort: http://172.22.0.2:31373/contents/aws
{"outcome":[{"id":"45640838","title":"AWS multiple services outage in us-east-1","url":"https://health.aws.amazon.com/health/status?ts=20251020"},{"id":"44972151","title":"AWS CEO says using AI to replace junior staff is 'Dumbest thing I've ever heard'","url":"https://www.theregister.com/2025/08/21/
stories: 17
Self-healing: deleting one pod
pod "nextwork-flask-backend-b76668fbc-6z9f8" deleted
deployment "nextwork-flask-backend" successfully rolled out
PASS: backend deployed, reachable via NodePort, self-healed to 3/3
Set kubectl context to "kind-nextwork-eks-cluster"
Image: "nextwork-flask-backend:latest" with ID "sha256:c005e11d662f6e7747ef3789b476dbdd7832045c82b09dc474f3501c69954a64" found to be already present on all nodes.

[exit code 0]
```

