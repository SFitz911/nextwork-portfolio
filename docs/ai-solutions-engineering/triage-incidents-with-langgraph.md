# Triage Incidents with LangGraph

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-triage-incidents-with-langgraph](https://github.com/SFitz911/nextwork-triage-incidents-with-langgraph) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/99102f24-d8e5-4201-add1-8b6e97e75030) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Triage Incidents with LangGraph](https://nextwork.ai/projects/99102f24-d8e5-4201-add1-8b6e97e75030) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a durable multi-agent CLI that triages incidents with team approvals.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 🟡 Partially completed. A LangGraph CLI routes INC-2041 to logs, deploys, and metrics specialists in parallel. A simulated crash resumes with only the failed specialist rerunning (SQLite checkpoints), and each owning team's approval gate pauses the flow until they decide. Then the runbook is published. The demo and tests pass.

## Overview

An alert fans out to three specialist agents at once using `Send`. Every step is checkpointed to SQLite, so if one specialist crashes, `resume` reruns only that one and keeps the others' findings. Each proposed fix belongs to a team, and the graph pauses at that team's `interrupt()` gate until it approves or rejects. When both teams have decided, a runbook is written.

**The guide's goals:**

- A parallel specialist triage flow that routes INC-2041 to logs, deploys, and metrics investigators. You can watch their completion order vary before their typed findings merge into one diagnosis.
- A crash-safe recovery workflow that keeps completed logs and deploys findings. You can restart the CLI and see only the failed metrics investigation run again.
- A team-owned approval process that remains paused until each service owner decides. The published runbooks/inc-001.md runbook contains approved actions plus a complete decision audit log.
- Secret Mission: Finish a live web status page in Cloud Shell Web Preview that shows saved findings, team decisions, pending approvals, and the runbook without resuming the workflow.
- A Google Cloud account with billing enabled for usage-based model requests.
- Access to Google Cloud Shell , which includes Git, Python, pip, and the Google Cloud CLI.
- Basic familiarity with Python and LangGraph .

## Skills & tools

LangGraph, Multi-agent orchestration, Checkpointing (SQLite), Human-in-the-loop, Python

## What I built

- `triage.py`: the graph and CLI (`start`, `resume`, `approve`, `reject`, `status`).
- `incidents.json`: the fictional INC-2041 evidence.
- `demo.sh`: the full story (crash → resume → payments approves → checkout rejects → runbook).
- `test_triage.py`: crash/resume and approval-gate tests.

## Steps (following the NextWork guide)

1. Set Up the Starter Repo
2. Build Specialist Agents
3. Route Alerts in Parallel
4. Resume a Crashed Specialist
5. Gate Fixes by Team

## How to run

```bash
pip install -r requirements.txt
bash demo.sh
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-triage-incidents-with-langgraph/blob/main/docs/verification.txt).

```bash
PYTHON=/workspace/nextwork-portfolio/.venv/bin/python bash demo.sh && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_triage.py
```

## What isn't done, and why

The guide's starter repo uses Gemini-backed specialist agents in Cloud Shell. I wrote the workflow from scratch with deterministic, evidence-based specialists (no API key), so the reasoning is rules over fictional incident data rather than an LLM. The LangGraph mechanics (Send fan-out, checkpoints, interrupt gates) are real. The secret mission isn't done.

---

Original project: <https://nextwork.ai/projects/99102f24-d8e5-4201-add1-8b6e97e75030> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-triage-incidents-with-langgraph/blob/main/docs/verification.txt):

```text
$ PYTHON=/workspace/nextwork-portfolio/.venv/bin/python bash demo.sh && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_triage.py

== start with the metrics specialist crashing ==
  [logs] 2 payment-client timeouts and a retry storm
  [deploys] payments-gateway v2.14.0 deployed at 11:58: lowered connection pool from 50 to 5
  !! metrics specialist crashed (simulated). Completed work is checkpointed; run `resume`.
  findings from: ['deploys', 'logs']; waiting on: nothing; next: ('specialist',)

== resume: only metrics reruns ==
  [metrics] payments p99 up 17x while checkout CPU is flat: dependency, not capacity
  root cause (all specialists agree: payments-gateway); 2 gated fixes proposed
  findings from: ['deploys', 'logs', 'metrics']; waiting on: ['payments', 'checkout']; next: ('gate_payments', 'gate_checkout')

== payments approves ==
  findings from: ['deploys', 'logs', 'metrics']; waiting on: ['checkout']; next: ('gate_checkout',)

== checkout rejects (prefers its own fix) ==
  runbook published: runbooks/inc-2041.md
  findings from: ['deploys', 'logs', 'metrics']; waiting on: nothing; next: ()

# Runbook INC-2041: checkout-api error rate above 5%

## Findings
- **deploys**: payments-gateway v2.14.0 deployed at 11:58: lowered connection pool from 50 to 5
- **logs**: 2 payment-client timeouts and a retry storm
- **metrics**: payments p99 up 17x while checkout CPU is flat: dependency, not capacity

## Gated fixes
- [REJECTED] (checkout) Cap checkout retries at 2 with jitter to stop the retry storm
- [APPROVED] (payments) Roll back payments-gateway to v2.13.x (restore pool size 50)
DEMO OK
..                                                                       [100%]
2 passed in 4.86s

[exit code 0]
```

