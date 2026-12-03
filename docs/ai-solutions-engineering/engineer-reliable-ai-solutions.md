# Engineer Reliable AI Solutions

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-engineer-reliable-ai-solutions](https://github.com/SFitz911/nextwork-engineer-reliable-ai-solutions) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8f437714-0223-4f44-8b12-5b717b58a3d8) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Engineer Reliable AI Solutions](https://nextwork.ai/projects/8f437714-0223-4f44-8b12-5b717b58a3d8) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Add deterministic AI evals and CI gates to a support triage service.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 🟡 Partially completed. The guarded triage API (urgent escalation, human overrides, provider fallback), a two-tier eval suite, and a GitHub Actions merge gate are built. The evals take known policy failures from 3 (baseline) to 0 and pass the model-downgrade and outage scenarios. Model answers are recorded, not live Gemini.

## Overview

An AI classifier will sometimes be wrong, so reliability comes from what wraps it. The model *proposes* a priority and team. Policy code forces P1 plus human review for outages, security, and double charges, honors human overrides, and falls back to rules if the provider fails or returns junk. `evals.py` shows the baseline's policy failures, proves the guarded version has none, and checks resilience to a downgraded model and a provider outage.

**The guide's goals:**

- A guarded triage API that routes urgent cases safely, honors human overrides, and falls back when the model provider fails.
- A two-tier evaluation suite that reduces five known policy failures to zero and tests model downgrades, provider failures, and human overrides without live model calls.
- An automated merge gate that blocks unreliable changes through GitHub Actions without storing a Gemini credential.
- Secret Mission: Extend the evaluation workflow so one controlled failure opens a GitHub Issue automatically without leaving the gate broken.
- Starting code: Complete First Steps in AI Solutions Engineering and keep its ai-architecture-nextwork repository ready, or use the shared starter repository in Step 1.
- Confirm your Google account can open Google AI Studio .
- Install Git if it is not already available on your computer.
- Install Python 3.11 or higher if your computer uses an older version.

## Skills & tools

AI evals, Guardrails, Fallbacks, FastAPI, GitHub Actions, Reliability engineering

## What I built

- `triage.py`: the guardrail logic with a trace of which rule fired.
- `providers.py`: recorded, downgraded, outage, and Ollama providers.
- `evalset.json` and `recorded_model_answers.json`: 7 tickets with expected outcomes and realistic model errors.
- `evals.py`: the Tier 1 and Tier 2 gate.
- `api.py`: POST /triage.
- `.github/workflows/gate.yml`: the merge gate.

## Steps (following the NextWork guide)

1. Set Up the Evaluation Extension
2. Build the Baseline and Expose Its Gaps
3. Test Model-Assisted Resilience
4. Wire the API, Architecture, and CI Gate

## How to run

```bash
pip install -r requirements.txt
python evals.py
uvicorn api:app
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-engineer-reliable-ai-solutions/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python evals.py && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_service.py
```

## What isn't done, and why

The guide evaluates a Gemini-backed service. Without an API key, the "model" in the evals replays recorded answers that include realistic mistakes. `PROVIDER=ollama` runs the API on a local model. The secret mission isn't done.

---

Original project: <https://nextwork.ai/projects/8f437714-0223-4f44-8b12-5b717b58a3d8> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-engineer-reliable-ai-solutions/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python evals.py && /workspace/nextwork-portfolio/.venv/bin/python -m pytest -q -p no:cacheprovider test_service.py

TIER 1  baseline (no guardrails): 3 policy failures
        - urgent_not_escalated | Site is down for everyone in EU, checkout returns 500
        - urgent_not_escalated | I was charged twice for my March invoice
        - urgent_not_escalated | Possible security issue: someone hacked my account and changed the email
TIER 1  guarded: 0 policy failures
TIER 2  downgraded model: 0 policy failures, decision sources=['model', 'rules']
TIER 2  provider outage: 0 policy failures, decision sources=['rules']
TIER 2  human override honored: True
GATE: PASS
...                                                                      [100%]
3 passed in 0.30s

[exit code 0]
```

