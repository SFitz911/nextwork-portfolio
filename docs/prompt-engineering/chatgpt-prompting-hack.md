# ChatGPT Prompting Hack

| | |
|---|---|
| **Category** | Prompt Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-chatgpt-prompting-hack](https://github.com/SFitz911/nextwork-chatgpt-prompting-hack) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/5af15a1f-39bc-4e78-a881-bd5576183eeb) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [ChatGPT Prompting Hack](https://nextwork.ai/projects/5af15a1f-39bc-4e78-a881-bd5576183eeb) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Master prompt engineering to get better ChatGPT results every time.*

**Category:** Learning › Prompt Engineering  
**Status:** 🟡 Partially completed. The GOCB framework template, a before/after comparison, and the meta-prompting template all ran on a local model (outputs saved). The secret mission (a macOS keyboard shortcut) isn't done.

## Overview

Two habits for better results: **structure** every prompt as Goal, Context, Output, and Boundaries, and **meta-prompt**, where you give a rough idea and let the model ask clarifying questions, then rewrite your prompt. Each technique is shown as a before/after pair.

**The guide's goals:**

- A structured prompting framework (Goal, Context, Output, and Boundaries) that tells ChatGPT exactly what to do, what to know, what to produce, and what to avoid.
- A meta-prompting technique where you give ChatGPT a rough idea and it asks clarifying questions, then rewrites your prompt for you.
- Secret Mission: Turn your meta-prompting template into a macOS keyboard shortcut so you can trigger it instantly from any text field.

## Skills & tools

Prompt engineering, GOCB framework, Meta-prompting, Ollama

## What I built

- `prompts/1-vague.md` vs `prompts/2-structured-gocb.md`: the same task, before and after the framework.
- `prompts/3-meta-prompt.md`: a two-turn meta-prompt (the model asks questions, I answer, and it writes the final prompt).
- `TEMPLATES.md`: reusable copy-paste templates.
- `run_prompts.py`: runs every prompt (including multi-turn follow-ups) on a local model.
- `outputs/`: the real responses from the verification run.

## Steps (following the NextWork guide)

1. Structure Your Prompt
2. Let ChatGPT Write Your Prompts

## How to run

```bash
ollama pull qwen2.5:1.5b
pip install ollama
python run_prompts.py        # writes outputs/*.md
```
To use the prompts with ChatGPT/Claude, paste the files from `prompts/` (turns are separated by `---FOLLOWUP---`).

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-chatgpt-prompting-hack/blob/main/docs/verification.txt).

```bash
rm -rf outputs &&  PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python run_prompts.py && python3 check_outputs.py Goal
```

## What isn't done, and why

The guide runs these prompts in ChatGPT (a signed-in account). I didn't use an account, so every prompt ran on a small local model (qwen2.5:1.5b via Ollama). The prompts and techniques are the deliverable, and the outputs are real but weaker than a frontier model's. The secret mission needs macOS Shortcuts.

---

Original project: <https://nextwork.ai/projects/5af15a1f-39bc-4e78-a881-bd5576183eeb> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-chatgpt-prompting-hack/blob/main/docs/verification.txt):

```text
$ rm -rf outputs &&  PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python run_prompts.py && python3 check_outputs.py Goal

wrote outputs/1-vague.md (1 turn(s))
wrote outputs/2-structured-gocb.md (1 turn(s))
wrote outputs/3-meta-prompt.md (2 turn(s))
OK 1-vague.md: 306 words
OK 2-structured-gocb.md: 249 words
OK 3-meta-prompt.md: 459 words
OK some output mentions 'Goal': 1-vague.md

[exit code 0]
```

