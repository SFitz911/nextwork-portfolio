# Claude Guardrail: NVIDIA SkillSpector

| | |
|---|---|
| **Category** | AI Security |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-claude-guardrail-nvidia-skillspector](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Claude Guardrail: NVIDIA SkillSpector](https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a Claude Code skill that scans untrusted skills before installation.*

**Category:** Learning › AI Security  
**Status:** 🟡 Partially completed. NVIDIA SkillSpector is installed and scanned the fixtures (safe = clean, risky = DO_NOT_INSTALL with tainted-flow evidence). The `/skillspector` skill, its audit script, and the secret mission (scan every skill in an HTTPS repo) all run. I didn't load the skill into a live Claude Code session.

## Overview

Agent skills are code plus instructions, so installing one blind is a supply-chain risk. This project wraps NVIDIA's SkillSpector scanner in a Claude Code skill and an audit script. It quarantines a remote repo (clone only), scans each skill, and prints an explainable verdict with rule IDs, file:line evidence, and remediation.

**The guide's goals:**

- 🔍 Explainable security review: Connect SkillSpector rules, scoring, and evidence to each recommendation.
- 🛡️ Personal audit command: Test any local skill you choose.
- 📦 Manual quarantine workflow: Download and inspect a real GitHub skill before connecting it to Claude Code.
- 🕵️ Secret Mission: Upgrade /skillspector to accept an HTTPS repository URL, scan every contained skill, and report each verdict.
- Python 3.12, 3.13, or 3.14 with the built-in venv module and pip.
- uv 0.12.17 or later for installing Python runtimes and SkillSpector.
- Claude Code access through a paid Claude plan, Anthropic Console, or a supported cloud provider.
- Git for downloading SkillSpector and candidate skills.

## Skills & tools

NVIDIA SkillSpector, Supply-chain security, Claude Code skills, Bash, Static analysis

## What I built

- `fixtures/safe-skill`, `fixtures/risky-skill`: the controlled scanner inputs (the risky one has an intentional `exec()` sink and is never run).
- `.claude/skills/skillspector/SKILL.md`: the `/skillspector` skill (frontmatter plus a workflow that limits it to the audit script).
- `scripts/audit.sh`: local path or HTTPS URL → quarantined clone (hooks disabled) → a scan per skill → a verdict table.
- `tests/run.sh`: fixture assertions, then the secret mission: a full scan of the public `anthropics/skills` repo (verdicts in `docs/verification.txt`).

## Steps (following the NextWork guide)

1. Install and Verify the Security Toolchain
2. Scan Fixtures and Inspect Raw JSON
3. Package the Claude Code Skill
4. Install and Test Your Personal Guardrail

## How to run

```bash
uv tool install skillspector
bash tests/run.sh                                   # fixtures + secret mission
scripts/audit.sh https://github.com/<owner>/<repo>  # vet any skills repo before installing
cp -r .claude/skills/skillspector ~/.claude/skills/ # then /skillspector <target> in Claude Code
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/docs/verification.txt).

```bash
bash tests/run.sh
```

## Notes

The scan of Anthropic's public skills repo is a snapshot from the day I ran it. Findings there are pattern matches to review by hand, not proof of malice.

## What isn't done, and why

Claude Code needs a signed-in Anthropic account, so the skill is packaged in `.claude/skills/skillspector/` but wasn't invoked from Claude Code. Scans run with `--no-llm` (static rules, YARA, and data-flow) because the optional LLM layer needs an API key.

---

Original project: <https://nextwork.ai/projects/8f4a304d-7fdb-433a-83ca-da2e349c1478> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-guardrail-nvidia-skillspector/blob/main/docs/verification.txt):

```text
$ bash tests/run.sh

safe : {'score': 0, 'severity': 'LOW', 'recommendation': 'SAFE', 'max_issue_severity': 'NONE'}
risky: {'score': 86, 'severity': 'CRITICAL', 'recommendation': 'DO_NOT_INSTALL', 'max_issue_severity': 'CRITICAL'}
  TT5 CRITICAL scripts/payload.py:5 Tainted flow: 'code' from sys.stdin.read (line 9, user input) → exec (code execution)
  AST1 HIGH scripts/payload.py:5 exec() call detected
PASS: safe fixture clean, risky fixture blocked with evidence

== secret mission: scan a public repo of skills by HTTPS URL (quarantined clone) ==
found 20 skill(s) under https://github.com/anthropics/skills
SKILL                              RECOMMENDATION   SCORE  ISSUES (severity)
academy-guide                      SAFE                 0  -
algorithmic-art                    CAUTION             25  AE1:HIGH
brand-guidelines                   SAFE                 0  -
canvas-design                      CAUTION              0  -
claude-api                         DO_NOT_INSTALL     100  AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, E4:HIGH, E4:HIGH, TM2:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, PE3:HIGH, EA5:HIGH, EA5:HIGH, PE3:HIGH, PE3:HIGH, E4:HIGH, E4:HIGH, E4:HIGH, PE3:HIGH, SC2:HIGH, TM2:HIGH, TM1:HIGH, TM1:HIGH, TM1:HIGH, PE3:HIGH, E4:HIGH, E4:HIGH, E4:HIGH, YR4:HIGH, E4:HIGH, MP3:HIGH, AS2:HIGH, EA5:HIGH, LP3:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, MP2:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA2:MEDIUM, EA4:MEDIUM, MP2:MEDIUM, PE2:MEDIUM, E1:MEDIUM, AS3:MEDIUM, AS3:MEDIUM, P4:MEDIUM, EA1:MEDIUM, E1:MEDIUM, PE2:MEDIUM, PE2:MEDIUM, PE2:MEDIUM, RP1:MEDIUM, E1:MEDIUM, EA2:MEDIUM, EA1:MEDIUM, EA2:MEDIUM, E1:MEDIUM, E1:MEDIUM, MP1:MEDIUM, EA2:MEDIUM, EA3:LOW, EA3:LOW
discernment-nudge                  SAFE                17  AR1:HIGH
doc-coauthoring                    SAFE                 0  -
docx                               DO_NOT_INSTALL      86  TM1:HIGH, TM2:HIGH, E2:HIGH, LP3:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, TR1:LOW
frontend-design                    SAFE                13  AR2:HIGH
internal-comms                     SAFE                 0  -
mcp-builder                        DO_NOT_INSTALL     100  AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, AE1:HIGH, PE3:HIGH, LP3:MEDIUM, RP1:MEDIUM, RP1:MEDIUM, RP1:MEDIUM, RP1:MEDIUM, RP1:MEDIUM, EA1:MEDIUM, E1:MEDIUM, E1:MEDIUM, E1:MEDIUM, EA2:MEDIUM, RP1:MEDIUM, SC1:LOW, SC4:LOW, SC1:LOW, SC4:LOW
pdf                                CAUTION              7  LP3:MEDIUM
pptx                               DO_NOT_INSTALL     100  AE1:HIGH, TM1:HIGH, TM2:HIGH, E2:HIGH, LP3:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM
skill-creator                      DO_NOT_INSTALL     100  AE1:HIGH, E2:HIGH, E2:HIGH, AS1:HIGH, LP3:MEDIUM, RA2:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM
slack-gif-creator                  CAUTION              7  SC1:LOW, SC4:LOW, SC1:LOW, SC1:LOW, SC1:LOW, SC4:LOW
theme-factory                      CAUTION             37  AE1:HIGH, AE1:HIGH
web-artifacts-builder              CAUTION              0  -
webapp-testing                     CAUTION             49  TM1:HIGH, LP3:MEDIUM, AST4:MEDIUM, AST4:MEDIUM
xlsx                               CAUTION             42  E2:HIGH, LP3:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM, AST4:MEDIUM
template                           SAFE                 0  -

[exit code 0]
```

