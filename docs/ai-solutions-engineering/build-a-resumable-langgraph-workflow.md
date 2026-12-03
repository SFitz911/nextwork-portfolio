# Build a Resumable LangGraph Workflow

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-resumable-langgraph-workflow](https://github.com/SFitz911/nextwork-build-a-resumable-langgraph-workflow) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f94db9b2-1157-404b-a559-83e8752f2f86) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Resumable LangGraph Workflow](https://nextwork.ai/projects/f94db9b2-1157-404b-a559-83e8752f2f86) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a resumable incident workflow with LangGraph, approvals, and audit trails.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 🟡 Partially completed. The unsafe auto-publisher, then the risk policy plus human approval, an ordered audit trail, and resume-after-restart from SQLite all run. The secret-mission checkpoint inspector reads saved state without resuming. The demo and tests pass.

## Overview

This project starts with a deliberately unsafe auto-publisher, where the analysis goes straight to action. It then adds a risk policy: irreversible or all-user actions are high risk and pause at a human `interrupt()`. Every stage appends an audit event. The SQLite checkpointer lets a brand-new process pick up the paused incident and finish it.

**The guide's goals:**

- 🚨 Complete incident loop: Take an outage through AI analysis, risk policy, and approval.
- 🧾 Decision trail: See each policy result, operator decision, and audit event in order.
- 🔁 Checkpoint recovery: Restart the program and resume the incident from SQLite.
- 💎 Secret Mission: Build a checkpoint inspector that reads saved state without resuming.
- A Google Account .
- A Google Cloud billing account .

## Skills & tools

LangGraph, Human-in-the-loop, Risk policies, Audit trails, SQLite checkpoints

## What I built

- `workflow.py`: the graph with `--unsafe` (step 1) vs policy and approval (steps 2-3), plus `start`/`decide` commands.
- `inspect_checkpoint.py`: a read-only checkpoint inspector (secret mission).
- `demo.sh` and `test_workflow.py`: 5 tests.

## Steps (following the NextWork guide)

1. Set Up the Cloud Shell Environment
2. Build the Unsafe Auto-Publisher
3. Add Risk Policy and Human Approval
4. Resume the Approved Workflow

## How to run

```bash
pip install -r requirements.txt
bash demo.sh
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-resumable-langgraph-workflow/blob/main/docs/verification.txt).

```bash
PYTHON=/workspace/nextwork-portfolio/.venv/bin/python bash demo.sh && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_workflow.py
```

## What isn't done, and why

The guide runs in Google Cloud Shell with Gemini doing the analysis. I ran locally, and the analysis step is deterministic over fictional incidents. A local model can phrase the summary by setting `ANALYST_MODEL=qwen2.5:1.5b`. The workflow, policy, approvals, audit trail, and checkpoints are the real deliverable.

---

Original project: <https://nextwork.ai/projects/f94db9b2-1157-404b-a559-83e8752f2f86> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-resumable-langgraph-workflow/blob/main/docs/verification.txt):

```text
$ PYTHON=/workspace/nextwork-portfolio/.venv/bin/python bash demo.sh && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_workflow.py

== 1. the unsafe auto-publisher: a risky action goes out with no human ==
INC-7: next=done published=True
   {"t": "17:44:54", "stage": "analysis", "summary": "Login service returning 503 for 40% of users after config push", "action": "Restart all auth pods and purge the session cache"}
   {"t": "17:44:54", "stage": "publish", "published": true, "action": "Restart all auth pods and purge the session cache"}

== 2. with risk policy: low-risk INC-8 publishes, high-risk INC-7 pauses ==
INC-8: next=done published=True
   {"t": "17:44:55", "stage": "analysis", "summary": "Stale cache on marketing page", "action": "Purge CDN cache for /pricing"}
   {"t": "17:44:55", "stage": "policy", "risk": "low", "rule": "irreversible or all-user blast radius => high"}
   {"t": "17:44:55", "stage": "publish", "published": true, "action": "Purge CDN cache for /pricing"}
INC-7: next=('approval',) published=False
   {"t": "17:44:56", "stage": "analysis", "summary": "Login service returning 503 for 40% of users after config push", "action": "Restart all auth pods and purge the session cache"}
   {"t": "17:44:56", "stage": "policy", "risk": "high", "rule": "irreversible or all-user blast radius => high"}

== 3. restart: a NEW process inspects the checkpoint read-only, then the operator approves ==
INC-7: 4 checkpoints saved
latest step: 2 | pending interrupt: True
risk: high | decision: (none yet) | published: False
audit events: 2
INC-7: next=done published=True
   {"t": "17:44:56", "stage": "analysis", "summary": "Login service returning 503 for 40% of users after config push", "action": "Restart all auth pods and purge the session cache"}
   {"t": "17:44:56", "stage": "policy", "risk": "high", "rule": "irreversible or all-user blast radius => high"}
   {"t": "17:44:58", "stage": "operator", "decision": "approve", "note": "Confirmed with auth on-call; restart in waves"}
   {"t": "17:44:58", "stage": "publish", "published": true, "action": "Restart all auth pods and purge the session cache"}
.....                                                                    [100%]
5 passed in 7.95s

[exit code 0]
```

