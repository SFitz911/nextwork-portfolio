# Route AI Requests with LiteLLM

| | |
|---|---|
| **Category** | AI Solutions Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-route-ai-requests-with-litellm](https://github.com/SFitz911/nextwork-route-ai-requests-with-litellm) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Route AI Requests with LiteLLM](https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Deploy a LiteLLM gateway that routes Gemini requests with Jev on Google Cloud.*

**Category:** Learning › AI Solutions Engineering  
**Status:** 🟡 Partially completed. The LiteLLM gateway runs locally in Docker with Postgres behind it, and the Admin UI and DB health checks pass. The two Gemini aliases are mapped to local Ollama models with notional Gemini-like prices. I ran the guide's benchmark.py for the fixed-model baseline and two complexity routers, compared routing, latency and spend from the gateway's own logs, proved the secret mission's budget guardrail (third request rejected with budget_exceeded), then tore everything down. Google Cloud (Cloud Run, Cloud SQL, Vertex AI Gemini, Secret Manager) and the TypeSafe Jev classifier need accounts I can't create, so they're replaced locally.

## Overview

Sending every prompt to the same mid-priced model wastes money on easy requests. An AI gateway sits between apps and models. It hands out scoped virtual keys, routes each request to a model tier by complexity, and records spend, so a hard budget can stop runaway costs. The guide deploys this on Cloud Run with Vertex AI Gemini and the Jev classifier. This build runs the same LiteLLM features locally.

**The guide's goals:**

- 🚪 Live, authenticated AI gateway: Send requests through the deployed gateway and see the model responses it returns.
- 📊 Repeatable cost benchmark: Compare fixed-model requests with routed requests using the same prompt set.
- 🕵️‍♂️ Evidence-backed case study: Connect each routing choice to model selection, latency, classifier cost, and total spend.
- 💎 Secret Mission: Set a small virtual-key budget, exhaust it, and observe LiteLLM reject the next request with HTTP 422.
- Access to Google Cloud Shell from a billing-enabled Google Cloud project
- A TypeSafe AI account for your Jev API key.
- Basic familiarity with the gcloud CLI, Terraform, and Docker

## Skills & tools

LiteLLM, AI gateways, Docker, PostgreSQL, Model routing, Cost controls

## What I built

- `config.yaml`: the guide's aliases `gemini-flash-lite` → `ollama_chat/qwen2.5:0.5b` and `gemini-flash` → `ollama_chat/qwen2.5:1.5b`, priced at $0.10/$0.40 and $0.30/$2.50 per 1M tokens so spend and budgets behave as they would in the cloud. There are two routers in place of `jev-router`: `heuristic-router` (LiteLLM's built-in rule-based scorer) and `llm-router` (`classifier_type: llm`, with the small local model as classifier, which is the closest match to Jev because a model picks the tier and its cost is billed). Both keep the guide's tiers and `return_raw_model_name: true`.
- `up.sh` / `down.sh`: stand-ins for the guide's Terraform apply/destroy. They run Postgres 16 and the LiteLLM proxy on host networking. The master key and DB password are generated into `~/.nw-litellm/` outside the repo (the guide keeps them in Secret Manager). `Dockerfile` follows the guide's image layout with the config baked in.
- `benchmark.py`: the guide's script unchanged except for the MODELS map (`routed` → heuristic-router, plus `routed-llm`). It ran with a $1 `benchmark-key` virtual key (`docs/run-*.txt`, `docs/benchmark-*.csv`).
- `compare.py` → `docs/comparison.md`: the "Compare Routing, Latency, and Spend" step. It matches CSV rows by case and computes the latency difference. Routing decisions (tier, cause, signals) and per-request spend come from `/spend/logs`, the API behind the Admin UI's Logs and Usage pages. The classifier calls show up as separate spend records, as the TypeSafe calls do in the guide.
- Results: baseline 4/4 on gemini-flash (avg 3.6 s). The heuristic router sent all four to the lite model (SIMPLE ×3, MEDIUM for "step by step"): faster (avg 2.4 s, every case quicker) and cheaper, but it under-tiered the COMPLEX/REASONING prompts. The LLM router classified all four as COMPLEX (the 0.5B classifier over-tiers) and added about $0.000033 of classifier cost per request (`x-litellm-classifier-cost` header). That's an honest picture of how much routing quality depends on the classifier.
- `secret_mission.py` → `docs/secret-mission.txt`: creates a `guardrail-key` with a $0.0008 max budget, spends it on two gemini-flash calls ($0.000413 each), and the third call is refused with `budget_exceeded` ("Current cost: 0.000826, Max budget: 0.0008"). The gateway blocks on its live spend counter before the DB copy catches up. The key is deleted afterwards.
- `docs/cleanup.txt`: the stack torn down (the guide's Clean Up step).

## Steps (following the NextWork guide)

1. Set Up Cloud Shell and Credentials
2. Deploy the Gateway and Admin UI
3. Measure the Fixed-Model Baseline
4. Add Jev Routing in the Admin UI
5. Compare Routing, Latency, and Spend

## How to run

```bash
ollama pull qwen2.5:0.5b && ollama pull qwen2.5:1.5b
OLLAMA_API_BASE=http://127.0.0.1:11434 ./up.sh
set -a; . ~/.nw-litellm/.env.local; set +a; export LITELLM_BASE_URL=http://127.0.0.1:4000
# create benchmark-key (Admin UI → Virtual Keys, or POST /key/generate with max_budget 1), export LITELLM_API_KEY
python3 benchmark.py baseline && python3 benchmark.py routed && python3 benchmark.py routed-llm
python3 compare.py && python3 secret_mission.py
./down.sh
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-route-ai-requests-with-litellm/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/.venv/bin/python -m py_compile benchmark.py compare.py secret_mission.py && /workspace/nextwork-portfolio/.venv/bin/python -c "import yaml;c=yaml.safe_load(open('config.yaml'));n=[m['model_name'] for m in c['model_list']];assert {'gemini-flash','gemini-flash-lite','heuristic-router','llm-router'}<=set(n),n" && bash -n up.sh && for m in baseline routed routed-llm; do test $(wc -l < docs/benchmark-$m.csv) -eq 5; done && grep -q budget_exceeded docs/secret-mission.txt && grep -q llm_classifier docs/comparison.md && echo LITELLM OK
```

## What isn't done, and why

The guide deploys on Google Cloud (Cloud Run, Cloud SQL, Artifact Registry, Secret Manager, Vertex AI Gemini 3.5 Flash/Flash-Lite) and routes with TypeSafe's hosted Jev classifier (`classifier_type: jev`). Both need accounts and billing I can't create, so here they're local Docker Postgres, the LiteLLM proxy, Ollama Qwen models with notional prices, and LiteLLM's own heuristic and LLM classifiers. Admin UI steps (virtual keys, Logs, Usage) were done through the same proxy API the UI calls, and the UI itself was only checked as reachable. The Terraform wasn't applied.

---

Original project: <https://nextwork.ai/projects/cbaf6dfa-47e0-4c46-9e9f-2bd53103eaee> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-route-ai-requests-with-litellm/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/.venv/bin/python -m py_compile benchmark.py compare.py secret_mission.py && /workspace/nextwork-portfolio/.venv/bin/python -c "import yaml;c=yaml.safe_load(open('config.yaml'));n=[m['model_name'] for m in c['model_list']];assert {'gemini-flash','gemini-flash-lite','heuristic-router','llm-router'}<=set(n),n" && bash -n up.sh && for m in baseline routed routed-llm; do test $(wc -l < docs/benchmark-$m.csv) -eq 5; done && grep -q budget_exceeded docs/secret-mission.txt && grep -q llm_classifier docs/comparison.md && echo LITELLM OK

LITELLM OK

[exit code 0]
```

