# Claude Code Skills Basics

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-claude-code-skills-basics](https://github.com/SFitz911/nextwork-claude-code-skills-basics) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Claude Code Skills Basics](https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build Git-powered Claude Code Skills that auto-commit and generate changelogs.*

**Category:** Learning › Claude Code  
**Status:** 🟡 Partially completed. I wrote both skills (`smart-commit`, `changelog`) with frontmatter, helper scripts, and the commit → changelog pipeline, plus the PostToolUse format hook (secret mission). A test runs the scripts and hook in a throwaway git repo. The skills weren't triggered inside Claude Code (needs a Claude account).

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
bash tests/run.sh
```

## What isn't done, and why

Skills are instructions that Claude Code loads when the description matches. Without a Claude account I couldn't watch Claude pick them up. What *is* proven: the SKILL.md files are well-formed, and every script they tell Claude to run works (`tests/run.sh`).

---

Original project: <https://nextwork.ai/projects/5bae2568-dd25-5e78-80f4-66a02afac9ca> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-claude-code-skills-basics/blob/main/docs/verification.txt):

```text
$ bash tests/run.sh

suggested: feat(src): update calc.py
suggested: fix(src): update calc.py
suggested: docs(root): update README.md
## 2026-12-02 (since v0.1.0)

### Features
- **calc**: add total() (8eaec1b)

### Fixes
- **calc**: ignore None values (258ba39)

### Docs
- usage section (7650e2b)
ALL SKILL CHECKS PASSED
formatted /tmp/tmp.3wtu4cASWU/src/messy.py. Tip: run /smart-commit when this change is done.

[exit code 0]
```

