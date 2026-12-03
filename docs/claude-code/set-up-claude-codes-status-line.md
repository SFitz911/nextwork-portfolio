# Set Up Claude Code's Status Line

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-set-up-claude-codes-status-line](https://github.com/SFitz911/nextwork-set-up-claude-codes-status-line) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/1b123e21-a5f0-5730-a342-17d9b54d1a83) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up Claude Code's Status Line](https://nextwork.ai/projects/1b123e21-a5f0-5730-a342-17d9b54d1a83) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Set up a live Claude Code status line showing model, context, and cost.*

**Category:** Learning › Claude Code  
**Status:** 🟡 Partially completed. I wrote the status-line script, including color-coded context warnings (secret mission), plus a safe installer. It's tested with fixture JSON in the shape Claude Code sends. It wasn't seen inside a live Claude Code session (needs a Claude account).

## Overview

Claude Code can run a command after each turn and show its output under the prompt. It pipes the session as JSON on stdin. `statusline.js` turns that into `model │ folder │ ⎇ branch │ ctx 62% │ $0.42`, with the context percentage green below 50%, yellow below 80%, and red with a `/compact` hint above that.

**The guide's goals:**

- 📊 A working Claude Code status line showing model, context percentage, and cost in real time.
- 📝 A Node.js status line script at ~/.claude/statusline.js, wired into settings.json.
- 🧹 Practical habits for using /compact and /clear to manage context efficiently.
- 💎 Secret Mission: Add color-coded context warnings with /compact and /clear advice.

## Skills & tools

Claude Code, Node.js, CLI tooling, ANSI colors, Testing with fixtures

## What I built

- `statusline.js`: the renderer (stdin JSON → one line).
- `settings.example.json`: the `statusLine` setting.
- `install.sh`: backs up and merges into ~/.claude/settings.json.
- `tests/`: 5 tests with 4 fixtures.
- `demo.sh`: renders every fixture.

## Steps (following the NextWork guide)

1. Get Your Tools Ready
2. Set Up Your Status Line
3. Customize Your Status Line

## How to run

```bash
node --test tests/*.test.js
bash demo.sh
bash install.sh   # then restart Claude Code
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-claude-codes-status-line/blob/main/docs/verification.txt).

```bash
node --test tests/*.test.js && bash demo.sh
```

## What isn't done, and why

The guide has Claude Code generate and install the status line in a signed-in session. This was built on a machine without a Claude account, so I wrote the script by hand and tested it with hand-written fixtures. The fixtures follow the documented status-line input fields (`model.display_name`, `workspace.current_dir`, `cost.total_cost_usd`, `context_window`). Field names may differ across Claude Code versions, and the script falls back gracefully.

---

Original project: <https://nextwork.ai/projects/1b123e21-a5f0-5730-a342-17d9b54d1a83> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-claude-codes-status-line/blob/main/docs/verification.txt):

```text
$ node --test tests/*.test.js && bash demo.sh

✔ low context is green, shows model, folder, cost (1.312949ms)
✔ medium context is yellow (0.227227ms)
✔ high context is red with a warning (0.214236ms)
✔ percent computed from token usage when used_percentage is absent (0.194919ms)
✔ works as a stdin command and survives junk input (91.524853ms)
ℹ tests 5
ℹ suites 0
ℹ pass 5
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 187.1716
tests/fixtures/high.json:    Sonnet │ my-app │ ctx 91% ⚠ consider /compact │ $3.75
tests/fixtures/low.json:     Opus │ my-app │ ctx 12% │ $0.42
tests/fixtures/mid.json:     Sonnet │ my-app │ ctx 62% │ $1.20
tests/fixtures/tokens.json:  Haiku │ my-app │ ctx 45% │ $0.42

[exit code 0]
```

