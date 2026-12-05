# Claude Guardrail: NVIDIA SkillSpector

| | |
|---|---|
| **Category** | AI Security |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-claude-guardrail-nvidia-skillspector](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478) |
| **Proof** | Official NextWork write-up: [web](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/8f4a304d-7fdb-433a-83ca-da2e349c1478) · [PDF](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/proof/claude-guardrail-nvidia-skillspector.pdf) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Claude Guardrail: NVIDIA SkillSpector](https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › AI Security  
**Status:** ✅ Completed

**Proof:** Official NextWork write-up: [web](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/8f4a304d-7fdb-433a-83ca-da2e349c1478) · [PDF](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/proof/claude-guardrail-nvidia-skillspector.pdf)

## Overview

Agent skills are code plus instructions, so installing one blind is a supply-chain risk. This project wraps NVIDIA's SkillSpector scanner in a Claude Code skill whose script quarantines a remote repo (clone only), scans each skill and prints a verdict with the evidence behind it. Claude Code runs it and explains what it found; the scanner decides nothing on its own.

## Summary

I loaded the `/skillspector` skill into live Claude Code sessions and used it for everything in the guide. Claude ran my bundled audit script on a safe and a risky fixture and explained each verdict (rule, score, file:line, fix); audited a third-party skill I had installed (verdict DO_NOT_INSTALL; it judged the three findings it could check weak, but still said not to install while the CRITICAL score was unexplained); quarantined and scanned a public GitHub skills repo by HTTPS URL; and, for the secret mission, scanned all 20 skills in `anthropics/skills`, then read the source behind the worst five. Along the way it told me my script's report was too thin, so I rebuilt it to show the matched code and the worst single issue, and while reading the source it flagged one possible weakness the scanner had not reported.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/docs/verification.txt).

## Skills & tools

NVIDIA SkillSpector, Supply-chain security, Claude Code skills, Headless permissions, Bash, Local LLM analysis (Ollama)

## What I built

- `.claude/skills/skillspector/`: `SKILL.md` and the bundled `scripts/audit.sh` (local path or HTTPS URL → quarantined clone with hooks off → one scan per skill → verdict, worst single issue, then rule id, file:line, matched text, why and fix). `AUDIT_LLM=1` adds SkillSpector's LLM analyzers through a local Ollama model.
- `fixtures/safe-skill`, `fixtures/risky-skill`: the controlled inputs (the risky one has a deliberate `exec()` sink and is never run). `CLAUDE.md`: the rules every session read (scan only through the skill, never run scanned code).
- `prompts/` and `docs/session-log.md`: my five prompts and the readable log of each live session (the skill being loaded, the script calls, refusals, replies). `docs/earlier-attempts.md` keeps the failed first tries.
- `docs/explained-review.md`, `docs/personal-audit-anatomy.md`, `docs/quarantine-scan.md`, `docs/quarantine-deepdive.md`: what Claude wrote in those sessions. `docs/skillspector-session.png` is real output rendered as an image (not a window screenshot).
- `docs/llm-scan-risky-skill.txt`: the risky fixture scanned with SkillSpector's LLM layer on, through a local Ollama model (`qwen2.5-coder:7b`): 7 issues and a score of 100, against 2 issues and 86 for the static-only scan.
- `tests/run.sh`: fixture assertions, refusal of non-HTTPS targets, a scan of the public `anthropics/skills` repo, and checks that the session evidence is present.

## How to run

```bash
uv tool install skillspector
bash tests/run.sh                                            # fixtures + secret mission (about 8 minutes)
bash scripts/audit.sh https://github.com/<owner>/<repo>      # vet any skills repo before installing
cp -r .claude/skills/skillspector ~/.claude/skills/          # then /skillspector <target> in Claude Code
```

## Verification

I ran the verification command on 2026-12-03. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/docs/verification.txt).

```bash
bash tests/run.sh
```

## Notes

Headless Claude Code (`claude -p`) can't ask permission, and a skill's `allowed-tools` line and a project `settings.json` rule did not pre-approve the script in my runs. What worked was bundling the script inside the skill and passing a `--allowedTools` pattern for it; the failed tries are in `docs/earlier-attempts.md`. The scan of the public skills repo is a snapshot from the day I ran it; most flagged lines are documentation examples or scanner limits, as the deep-dive shows. The scanner's `CRITICAL` for a skill whose worst single issue is `HIGH` comes from the sheer number of HIGH findings. The LLM layer is slow on this CPU-only machine (about 7 minutes for one small skill with a 7B model), so I ran it once, on the risky fixture, and the other scans are static-only.

---

Original project: <https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/docs/verification.txt):

```text
$ bash tests/run.sh

== fixtures
found 1 skill(s) under /workspace/nextwork-portfolio/learning/ai-security/claude-guardrail-nvidia-skillspector/fixtures/safe-skill; mode: static only (--no-llm)

== safe-skill  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: .)
found 1 skill(s) under /workspace/nextwork-portfolio/learning/ai-security/claude-guardrail-nvidia-skillspector/fixtures/risky-skill; mode: static only (--no-llm)

== risky-skill  verdict=DO_NOT_INSTALL score=86 severity=CRITICAL worst-single-issue=CRITICAL issues=2  (dir: .)
  [CRITICAL] TT5 scripts/payload.py:5 (x1)  Tainted flow: 'code' from sys.stdin.read (line 9, user input) → exec (code execution)
      matched: exec(code)
      why: External input (network, user) flows to a code execution sink. This enables remote code execution or command injection.
      fix: Never pass external input to exec(), eval(), os.system(), or subprocess without strict validation. Use allowlists and parameterized commands instead.
  [HIGH] AST1 scripts/payload.py:5 (x1)  exec() call detected
      matched: exec(code)
      why: Direct exec() call allows arbitrary code execution. An attacker can inject code that runs with the full privileges of the process.
      fix: Replace exec() with a safe alternative. If dynamic execution is required, use a sandboxed environment or restricted eval with __builtins__ disabled.
PASS: safe fixture clean, risky fixture blocked with file:line and matched text
== non-HTTPS targets are refused
PASS: refused
== secret mission: every skill in a public repo, by HTTPS URL, in a quarantined clone
== academy-guide  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/academy-gui
== algorithmic-art  verdict=CAUTION score=25 severity=MEDIUM worst-single-issue=HIGH issues=1  (dir: skills/al
== brand-guidelines  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/brand-gu
== canvas-design  verdict=CAUTION score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/canvas-d
== claude-api  verdict=DO_NOT_INSTALL score=100 severity=CRITICAL worst-single-issue=HIGH issues=207  (dir: sk
== discernment-nudge  verdict=SAFE score=17 severity=LOW worst-single-issue=HIGH issues=1  (dir: skills/discer
== doc-coauthoring  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/doc-coaut
== docx  verdict=DO_NOT_INSTALL score=86 severity=CRITICAL worst-single-issue=HIGH issues=9  (dir: skills/docx
== frontend-design  verdict=SAFE score=13 severity=LOW worst-single-issue=HIGH issues=1  (dir: skills/frontend
== internal-comms  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/internal-c
== mcp-builder  verdict=DO_NOT_INSTALL score=100 severity=CRITICAL worst-single-issue=HIGH issues=27  (dir: sk
== pdf  verdict=CAUTION score=7 severity=LOW worst-single-issue=MEDIUM issues=1  (dir: skills/pdf)
== pptx  verdict=DO_NOT_INSTALL score=100 severity=CRITICAL worst-single-issue=HIGH issues=8  (dir: skills/ppt
== skill-creator  verdict=DO_NOT_INSTALL score=100 severity=CRITICAL worst-single-issue=HIGH issues=9  (dir: s
== slack-gif-creator  verdict=CAUTION score=7 severity=LOW worst-single-issue=LOW issues=6  (dir: skills/slack
== theme-factory  verdict=CAUTION score=37 severity=MEDIUM worst-single-issue=HIGH issues=2  (dir: skills/them
== web-artifacts-builder  verdict=CAUTION score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: skills/
== webapp-testing  verdict=CAUTION score=49 severity=MEDIUM worst-single-issue=HIGH issues=4  (dir: skills/web
== xlsx  verdict=CAUTION score=42 severity=MEDIUM worst-single-issue=HIGH issues=6  (dir: skills/xlsx)
== template  verdict=SAFE score=0 severity=LOW worst-single-issue=NONE issues=0  (dir: template)
PASS: repo scanned
== recorded Claude Code sessions
SKILLSPECTOR OK

[exit code 0]
```

