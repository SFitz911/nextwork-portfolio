# Break a Distributed System on Purpose

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-break-a-distributed-system-on-purpose](https://github.com/SFitz911/nextwork-break-a-distributed-system-on-purpose) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Break a Distributed System on Purpose](https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a 3-node key-value store and observe the CAP theorem firsthand.*

**Category:** Learning › System Design & Kubernetes  
**Status:** ✅ Completed. I built the 3-node cluster and ran every experiment on Docker: CP-mode partition, AP-mode split-brain, and the secret mission (timestamp last-write-wins merge when the partition heals). The scripted experiment passed.

## Overview

A 3-node in-memory key-value store. Each node is a Flask container that replicates writes to its peers. Disconnecting a node from the Docker network simulates a partition and forces the CAP trade-off. In **CP** mode, writes are rejected unless every peer acknowledges them. In **AP** mode, writes always succeed and the nodes diverge (split-brain). For the secret mission, every value carries a timestamp, and a `/sync` anti-entropy endpoint merges diverged nodes with last-write-wins.

**The guide's goals:**

- A running 3-node distributed cluster built with Python, Flask, and Docker.
- Firsthand evidence of the CAP theorem by observing how a network partition forces a choice between consistency and availability.
- A clear mental model of CP vs AP systems that maps to real-world databases like PostgreSQL and Cassandra.
- Secret Mission: Add timestamp-based conflict resolution so nodes can automatically merge diverged data when the partition heals.

## Skills & tools

Distributed systems, CAP theorem, Replication, Network partitions, Split-brain, Conflict resolution (LWW), Docker networks, Docker Compose, Python, Flask

## What I built

- `app.py`: a node with `GET/PUT /data/<key>`, `POST /replicate`, `GET/POST /mode` (CP/AP switch at runtime) and `POST /sync` (anti-entropy pull from peers, merged by timestamp).
- `docker-compose.yml`: three nodes on a named `capnet` bridge network, ports 5001-5003.
- `experiment.sh`: an automated run of the whole guide. It covers normal replication, partitioning node3, a rejected write in CP mode, a split-brain write in AP mode, then healing and resolving the conflict.

## Steps (following the NextWork guide)

1. Set Up the Project and Build the Node
2. Launch the Cluster and Test Normal Operation
3. Simulate a Network Partition in CP Mode
4. Switch to AP Mode and Observe Split-Brain

## How to run

```bash
docker compose up --build -d
curl -X PUT localhost:5001/data/color -H 'Content-Type: application/json' -d '{"value":"blue"}'
curl localhost:5003/data/color                # replicated
docker network disconnect capnet node3        # partition!
curl -X PUT localhost:5001/data/city -H 'Content-Type: application/json' -d '{"value":"Tokyo"}'   # CP: 503
for p in 5001 5002 5003; do curl -X POST localhost:$p/mode -H 'Content-Type: application/json' -d '{"mode":"AP"}'; done
./experiment.sh                               # whole experiment, scripted
docker compose down
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-break-a-distributed-system-on-purpose/blob/main/docs/verification.txt).

```bash
DC='sudo docker compose' DOCKER='sudo docker' ./experiment.sh
```

## Notes

- **CP** behaves like PostgreSQL with synchronous replicas: correct but unavailable during a partition. **AP** behaves like Cassandra or DynamoDB: always writable, eventually consistent.
- Last-write-wins depends on synchronized clocks. Clock skew can silently drop writes, which is why real systems use vector clocks, CRDTs, or hybrid logical clocks.

---

Original project: <https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-break-a-distributed-system-on-purpose/blob/main/docs/verification.txt):

```text
$ DC='sudo docker compose' DOCKER='sudo docker' ./experiment.sh

== Step 2: normal operation (CP, no partition)
PASS: write color via node1 (200)
PASS: node on :5001 sees color (blue)
PASS: node on :5002 sees color (blue)
PASS: node on :5003 sees color (blue)
== Step 3: partition node3 in CP mode
PASS: CP write rejected during partition (503)
{"error":"Cannot reach node3:5000","reason":"Write rejected to maintain consistency (CP mode)"}

PASS: node1 did not apply rejected write (<missing>)
== Step 4: AP mode -> split-brain
PASS: AP write on node1 accepted while node3 is partitioned (200)
{"failed":["node3:5000"],"mode":"AP","node":"node1","replicated_to":["node2:5000"],"status":"ok"}

PASS: AP write on node3 accepted while node1 is partitioned (200)
{"failed":["node1:5000"],"mode":"AP","node":"node3","replicated_to":["node2:5000"],"status":"ok"}

PASS: split-brain: node1 says (node1-was-here)
PASS: split-brain: node3 says (node3-was-here)
== Secret mission: heal partition + timestamp conflict resolution
PASS: after sync, :5001 converged to newest write (node3-was-here)
PASS: after sync, :5002 converged to newest write (node3-was-here)
PASS: after sync, :5003 converged to newest write (node3-was-here)
ALL CAP EXPERIMENT CHECKS PASSED

[exit code 0]
```

