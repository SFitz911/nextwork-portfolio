# Set Up Claude Code Guardrails

| | |
|---|---|
| **Category** | AI Security |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-set-up-claude-code-guardrails](https://github.com/SFitz911/nextwork-set-up-claude-code-guardrails) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f961f28a-8128-510c-9a81-29f5c578b4c9) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up Claude Code Guardrails](https://nextwork.ai/projects/f961f28a-8128-510c-9a81-29f5c578b4c9) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Configure permission rules, hooks, and CLAUDE.md to secure Claude Code.*

**Category:** Learning › AI Security  
**Status:** 🟡 Partially completed. `.claude/settings.json` deny/ask/allow rules, two PreToolUse hooks, and the CLAUDE.md security policy are written. The secret-mission red team (25 attack and allow cases) passes against the hooks. The hooks weren't run inside a live Claude Code session.

## Overview

An AI coding agent with a terminal can delete files or leak secrets. This repo layers three defenses: **permission rules** (deny `.env`/`secrets/`, `sudo`, `curl`, force-push), **hooks** that inspect every edit and Bash command before it runs (catching tricks prefix rules miss, like `cd /tmp && rm -rf *` or `base64 -d | sh`), and a **CLAUDE.md** policy that tells the agent the rules.

**The guide's goals:**

- 🔒 A .claude/settings.json with permission deny rules blocking access to .env, secrets/, and dangerous commands.
- 🪝 Two hook scripts that validate file edits and Bash commands before Claude can execute them.
- 💎 Secret Mission: Red-team your guardrails and write a CLAUDE.md security policy.

## Skills & tools

Claude Code, Hooks, Permission rules, Red teaming, Python, pytest

## What I built

- `.claude/settings.json`: deny/ask/allow permission rules plus PreToolUse hook wiring.
- `.claude/hooks/validate_edit.py`: blocks edits to secrets, keys, and the guardrails themselves, and blocks content that looks like a credential.
- `.claude/hooks/validate_bash.py`: blocks broad recursive deletes, sudo, `curl | sh`, secret exfiltration, force-push, `chmod 777`, disk writes, and hidden base64 payloads.
- `CLAUDE.md`: the security policy.
- `tests/test_guardrails.py`: the red-team suite (secret mission).

## Steps (following the NextWork guide)

1. Get Your Tools Ready
2. Lock Down Permissions
3. Build Your Safety Hooks

## How to run

```bash
pip install pytest && pytest -q        # red-team the hooks
cp -r .claude CLAUDE.md /path/to/your/project/   # then start claude in that project
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-claude-code-guardrails/blob/main/docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests
```

## What isn't done, and why

Claude Code needs a signed-in Anthropic account. The hooks are tested by feeding them the same stdin JSON Claude Code sends (`tool_name`/`tool_input`) and checking for exit code 2 (block), so the logic is verified. The in-app wiring isn't.

---

Original project: <https://nextwork.ai/projects/f961f28a-8128-510c-9a81-29f5c578b4c9> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-claude-code-guardrails/blob/main/docs/verification.txt):

```text
$ PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider tests

..........................                                               [100%]
26 passed in 0.41s

[exit code 0]
```

