# Launch a Kubernetes Cluster

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-launch-a-kubernetes-cluster](https://github.com/SFitz911/nextwork-launch-a-kubernetes-cluster) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/aa8525df-82a0-5697-8721-a03b2db2c635) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Launch a Kubernetes Cluster](https://nextwork.ai/projects/aa8525df-82a0-5697-8721-a03b2db2c635) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Here's your beginner friendly intro to Kubernetes and AWS EKS!*

**Category:** Learning › System Design & Kubernetes  
**Status:** 🟡 Partially completed. I ran the cluster locally on kind (3 worker nodes) instead of EKS, including the secret mission's node-resilience test. The EKS, EC2, CloudFormation and IAM steps are written as config but not applied (no AWS account).

## Overview

This is the first project of the Kubernetes x AWS series. The guide launches an EKS cluster with `eksctl` from an EC2 instance, watches CloudFormation build it, and grants console access through an IAM access entry. Here I mirrored the cluster shape (3 worker nodes) locally with kind, proved workloads survive a node failure, and kept the exact eksctl config for EKS.

**The guide's goals:**

- 🌠 Launch and connect to an EC2 instance.
- ✨ Create your very own Kubernetes cluster.
- ☁️ Monitor cluster creation with CloudFormation.
- 🔑 Access your cluster using an IAM access entry.
- 💎 (Secret Mission) Test the resilience of your Kubernetes cluster.
- Part 1: You are here!
- Part 2: Set Up Kubernetes Deployment

## Skills & tools

Kubernetes, Amazon EKS, eksctl, kind, kubectl, Node groups, CloudFormation (concepts), IAM access entries (concepts), Resilience testing

## What I built

- `eksctl-cluster.yaml`: a declarative version of the guide's `eksctl create cluster` command (3 × t3.micro managed node group, Kubernetes 1.33).
- `kind-cluster.yaml` and `ensure-cluster.sh`: a local 1 control-plane + 3 worker cluster named `nextwork-eks-cluster`.
- `resilience-test.sh`: the secret mission adapted for local use. It spreads a deployment across the workers, stops one node, and confirms Kubernetes reschedules the pods and the replica count recovers. (On EKS, the Auto Scaling group would replace the node itself.)

## Steps (following the NextWork guide)

1. Launch and connect to an EC2 instance
2. Launch an EKS cluster (and get an error)
3. Launch an EKS cluster (for real this time)
4. Track how AWS creates your EKS cluster
5. Access EKS from the Management Console

## How to run

```bash
./ensure-cluster.sh            # creates the local 4-node kind cluster
kubectl get nodes -o wide
./resilience-test.sh           # stop a worker, then watch the pods reschedule
kind delete cluster --name nextwork-eks-cluster   # cleanup
# On AWS (costs money): eksctl create cluster -f eksctl-cluster.yaml
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-launch-a-kubernetes-cluster/blob/main/docs/verification.txt).

```bash
./ensure-cluster.sh && kubectl get nodes && ./resilience-test.sh
```

## What isn't done, and why

This guide runs on a paid AWS account: an EC2 control instance, EKS, CloudFormation, IAM access entries, and ECR. I didn't create an AWS account or spend money. I ran the Kubernetes parts on a local multi-node [kind](https://kind.sigs.k8s.io/) cluster instead, and included the AWS-side configuration (eksctl ClusterConfig and CLI commands) unapplied. To finish it on AWS, run `eksctl create cluster -f eksctl-cluster.yaml` with your own account.

---

Original project: <https://nextwork.ai/projects/aa8525df-82a0-5697-8721-a03b2db2c635> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-launch-a-kubernetes-cluster/blob/main/docs/verification.txt):

```text
$ ./ensure-cluster.sh && kubectl get nodes && ./resilience-test.sh

NAME                                 STATUS   ROLES           AGE   VERSION
nextwork-eks-cluster-control-plane   Ready    control-plane   73s   v1.31.2
nextwork-eks-cluster-worker          Ready    <none>          61s   v1.31.2
nextwork-eks-cluster-worker2         Ready    <none>          61s   v1.31.2
nextwork-eks-cluster-worker3         Ready    <none>          61s   v1.31.2
node/nextwork-eks-cluster-control-plane condition met
node/nextwork-eks-cluster-worker condition met
node/nextwork-eks-cluster-worker2 condition met
node/nextwork-eks-cluster-worker3 condition met
deployment.apps/resilience-demo created
Waiting for deployment "resilience-demo" rollout to finish: 0 out of 6 new replicas have been updated...
Waiting for deployment "resilience-demo" rollout to finish: 0 of 6 updated replicas are available...
Waiting for deployment "resilience-demo" rollout to finish: 1 of 6 updated replicas are available...
Waiting for deployment "resilience-demo" rollout to finish: 2 of 6 updated replicas are available...
Waiting for deployment "resilience-demo" rollout to finish: 3 of 6 updated replicas are available...
Waiting for deployment "resilience-demo" rollout to finish: 5 of 6 updated replicas are available...
deployment "resilience-demo" successfully rolled out
Pods per node before:
      2 nextwork-eks-cluster-worker
      2 nextwork-eks-cluster-worker2
      2 nextwork-eks-cluster-worker3
Stopping node nextwork-eks-cluster-worker ...
Node status: NotReady
Waiting for deployment "resilience-demo" rollout to finish: 4 of 6 updated replicas are available...
Waiting for deployment "resilience-demo" rollout to finish: 5 of 6 updated replicas are available...
deployment "resilience-demo" successfully rolled out
Pods per node after:
      3 nextwork-eks-cluster-worker2
      3 nextwork-eks-cluster-worker3
PASS: 6/6 replicas running on surviving nodes; nextwork-eks-cluster-worker after restart: Ready
Set kubectl context to "kind-nextwork-eks-cluster"

[exit code 0]
```

