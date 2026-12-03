# Claude Code Skills Basics

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-claude-code-skills-basics](https://github.com/SFitz911/nextwork-claude-code-skills-basics) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca) |
| **Proof** | [my NextWork write-up](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/5bae2568-dd25-5e78-80f4-66a02afac9ca) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Claude Code Skills Basics](https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build Git-powered Claude Code Skills that auto-commit and generate changelogs.*

**Category:** Learning › Claude Code  
**Status:** ✅ Completed. Both skills (`smart-commit`, `changelog`), their helper scripts, the commit → changelog pipeline, and the PostToolUse format hook (secret mission) are built and tested. In a live Claude Code session, typing `/smart-commit` loaded the skill, made a Conventional Commit, then chained into the changelog skill and committed CHANGELOG.md.

**Proof:** [my write-up of this project on NextWork](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/5bae2568-dd25-5e78-80f4-66a02afac9ca)

## Overview

Two project-level skills in `.claude/skills/`. `smart-commit` stages changes and proposes a Conventional Commit message from the diff. `changelog` turns the commits since the last tag into a grouped CHANGELOG section. smart-commit chains into changelog for `feat`/`fix` commits. A PostToolUse hook tidies every file Claude edits.

**The guide's goals:**

- 📄 A changelog skill that reads git log and generates a real CHANGELOG.md from your commit history.
- 🔖 A smart-commit skill that stages changes and creates git commits with conventional commit messages.
- ⚙️ A YAML frontmatter block that configures skill name, description, triggers, and tool permissions.
- 🔗 A dev pipeline that chains smart-commit and changelog into one automated workflow.
- 💎 Secret Mission: A Claude Code hook that auto-formats Python code every time Claude edits a file.

## Skills & tools

Claude Code skills, Git, Conventional Commits, Bash, Claude Code hooks

## What I built

- .claude/skills/smart-commit/: SKILL.md and scripts/suggest.sh.
- .claude/skills/changelog/: SKILL.md and scripts/changelog.sh.
- .claude/hooks/format.sh and .claude/settings.json: the PostToolUse hook (secret mission).
- tests/run.sh: an end-to-end check in a temporary repo.
- `docs/claude-code-session.md`: a live Claude Code run. `/smart-commit` → stage + `feat(src): …` commit → the changelog skill → `docs(changelog): update` commit.

## Steps (following the NextWork guide)

1. Set Up Claude Code and Git
2. Write Your First Skill
3. Add Frontmatter and Metadata
4. Build a Skill Pipeline

## How to run

```bash
bash tests/run.sh
# In your own repo: copy .claude/ in, start `claude`, and say "commit this" or "write a changelog"
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-code-skills-basics/blob/main/docs/verification.txt).

```bash
bash tests/run.sh && test -s docs/claude-code-session.md && grep -q 'Tool call' docs/claude-code-session.md && echo 'OK live Claude Code transcript present'
```

## Notes

**Model substitution:** the guide uses Claude Code with a Claude subscription. I don't have a Claude account, so I ran the real Claude Code CLI (v2.1.335) headlessly and pointed it at a substitute model, either a local Ollama model or a free OpenRouter model, through the Anthropic-compatible API (`ANTHROPIC_BASE_URL`). Claude Code's skills, hooks, settings, and tools behave the same; only the model answering is different. The full session transcript is in `docs/claude-code-session.md`.

---

Original project: <https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-code-skills-basics/blob/main/docs/verification.txt):

```text
$ bash tests/run.sh && test -s docs/claude-code-session.md && grep -q 'Tool call' docs/claude-code-session.md && echo 'OK live Claude Code transcript present'

suggested: feat(src): update calc.py
suggested: fix(src): update calc.py
suggested: docs(root): update README.md
## 2026-12-02 (since v0.1.0)

### Features
- **calc**: add total() (11672d5)

### Fixes
- **calc**: ignore None values (5839f9c)

### Docs
- usage section (367e8c1)
ALL SKILL CHECKS PASSED
OK live Claude Code transcript present
formatted /tmp/tmp.sTSO7GnFDF/src/messy.py. Tip: run /smart-commit when this change is done.

[exit code 0]
```

