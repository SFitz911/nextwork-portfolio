# Prompt Engineer a Lesson Plan

| | |
|---|---|
| **Category** | Prompt Engineering |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-prompt-engineer-a-lesson-plan](https://github.com/SFitz911/nextwork-prompt-engineer-a-lesson-plan) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f0040df9-b0f8-5424-88c8-d3668ad8bd2e) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Prompt Engineer a Lesson Plan](https://nextwork.ai/projects/f0040df9-b0f8-5424-88c8-d3668ad8bd2e) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a reusable prompt template that generates lesson plans with Claude.*

**Category:** Learning › Prompt Engineering  
**Status:** 🟡 Partially completed. A reusable XML-tagged lesson-plan template, a prompt iteration log (basic → role → XML → template), and the differentiated three-level version (secret mission) all ran on a local model. Outputs are saved.

## Overview

The iteration log shows how each technique changes the output: a one-line request, then role prompting, then XML tags that separate instructions from inputs. That ends in a fill-in-the-blanks template. The secret mission asks for three difficulty levels in one go.

**The guide's goals:**

- 🧩 A reusable prompt template incorporating role prompting, XML tags, and iterative refinement.
- 📝 A complete, standards-aligned lesson plan on your chosen topic rendered as a Claude Artifact.
- 🔄 A prompt iteration log showing progression from a basic prompt to an advanced, multi-technique prompt.
- 💎 Secret Mission: Add differentiated instruction to generate three difficulty-level lesson plans.

## Skills & tools

Role prompting, XML-tagged prompts, Iterative refinement, Prompt templates, Instructional design

## What I built

- `prompts/1-basic.md` → `prompts/3-xml.md`: the iteration log.
- `prompts/4-template.md`: the reusable template, filled in for a cloud-computing lesson.
- `prompts/5-differentiated.md`: three levels (secret mission).
- `run_prompts.py`: runs every prompt (including multi-turn follow-ups) on a local model.
- `outputs/`: the real responses from the verification run.

## Steps (following the NextWork guide)

1. Get Your Tools Ready
2. Write Your First Prompt
3. Level Up Your Prompts
4. Build Your Prompt Template

## How to run

```bash
ollama pull qwen2.5:1.5b
pip install ollama
python run_prompts.py        # writes outputs/*.md
```
To use the prompts with ChatGPT/Claude, paste the files from `prompts/` (turns are separated by `---FOLLOWUP---`).

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-prompt-engineer-a-lesson-plan/blob/main/docs/verification.txt).

```bash
rm -rf outputs &&  PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python run_prompts.py && python3 check_outputs.py Exit Ticket
```

## What isn't done, and why

The guide runs these prompts in Claude (rendered as an Artifact) (a signed-in account). I didn't use an account, so every prompt ran on a small local model (qwen2.5:1.5b via Ollama). The prompts and techniques are the deliverable, and the outputs are real but weaker than a frontier model's. The lesson plan is Markdown rather than a Claude Artifact.

---

Original project: <https://nextwork.ai/projects/f0040df9-b0f8-5424-88c8-d3668ad8bd2e> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-prompt-engineer-a-lesson-plan/blob/main/docs/verification.txt):

```text
$ rm -rf outputs &&  PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python run_prompts.py && python3 check_outputs.py Exit Ticket

wrote outputs/1-basic.md (1 turn(s))
wrote outputs/2-role.md (1 turn(s))
wrote outputs/3-xml.md (1 turn(s))
wrote outputs/4-template.md (1 turn(s))
wrote outputs/5-differentiated.md (1 turn(s))
OK 1-basic.md: 317 words
OK 2-role.md: 462 words
OK 3-xml.md: 584 words
OK 4-template.md: 540 words
OK 5-differentiated.md: 580 words
OK some output mentions 'Exit': 2-role.md
OK some output mentions 'Ticket': 2-role.md

[exit code 0]
```

