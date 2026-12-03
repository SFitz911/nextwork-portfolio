# Build a Claude Code Game Mod

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-build-a-claude-code-game-mod](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Claude Code Game Mod](https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a Claude Code mod that opens a typing game during each main turn.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** ✅ Completed. The while-you-wait mod is built, validated (`claude plugin validate` passes), and proven in live Claude Code sessions. When a main turn starts, `turn.start` renders and opens the typing sprint ("Claude is working"). When it ends, `turn.complete` opens the done page (banner shown, input disabled). The best score persists in localStorage across a full browser restart. Secret mission: the mod is packaged as a zip, a fresh user with an empty HOME and Claude Code config ran it from the zip, and a proof image shows the game beside the active turn.

## Overview

Waiting on an agent is dead time. This mod uses Claude Code's Mods API (`turn.start` / `turn.complete`, with `$.fs`, `$.process`, and `$.env` only, and no Node imports) to open a small typing sprint while Claude works, then flip it to a "Claude is done" page. A personal best is saved in localStorage.

**The guide's goals:**

- An automatic typing sprint that opens when turn.start detects a main Claude turn. You can play during the wait.
- A visible finish signal that opens when turn.complete fires. Safari shows Claude is done when the main turn ends.
- A persistent best score powered by localStorage. Your personal record survives normal Safari reloads and window closes.
- Secret Mission: A zipped plugin that a friend loads for one session. Your proof screenshot captures the game beside an active Claude Code turn.

## Skills & tools

Claude Code Mods API, Plugin packaging, JavaScript, localStorage, Browser testing

## What I built

- `while-you-wait/`: `.claude-plugin/plugin.json`, `hooks/hooks.json` (module hook), `hooks/register.js` (turn.start → working page, turn.complete → done page, main turns only), and `game/index.html` (typing sprint with a `__CLAUDE_STATUS__` token and a localStorage best score).
- `docs/claude-code-session.md` + `docs/browser-open-log.txt`: a live Claude Code 2.1.335 session with the plugin loaded (`--plugin-dir`). The hook opened `index.html` at turn start and `done.html` at turn end.
- `docs/game-working.png` / `docs/game-done.png`: what the browser showed for each state.
- `tests/game.test.mjs`: Playwright on the rendered pages checks scoring, the pink wrong-character state, the best score surviving a browser relaunch, and the done-state lock.
- Secret mission: `package.sh` validates and zips the mod. `friend_test.sh` unpacks it for a brand-new user (empty HOME and Claude Code config) and runs one turn (`docs/friend-test.txt`: both pages opened). `docs/proof-game-beside-turn.png` shows the game next to the active turn.

## Steps (following the NextWork guide)

1. Qualify Your Mac and Set Up Ghostty
2. Play Intermission and Decode Its Hooks
3. Create Your First Working Mod
4. Add the Completion-Aware Typing Game
5. Persist the High Score and Validate

## How to run

```bash
claude plugin validate ./while-you-wait
claude --plugin-dir ./while-you-wait          # the game opens on each main turn
bash package.sh                                  # secret mission: while-you-wait.zip
```
On Linux, set `WYW_OPENER=xdg-open` (the guide's default is macOS `open`, which opens Safari).

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod/blob/main/docs/verification.txt).

```bash
/workspace/nextwork-portfolio/tools-node/cc/node_modules/.bin/claude plugin validate ./while-you-wait | tail -1 && CLAUDE=/workspace/nextwork-portfolio/tools-node/cc/node_modules/.bin/claude bash package.sh >/dev/null && test -s while-you-wait.zip && grep -q 'FRIEND TEST OK' docs/friend-test.txt && grep -c opened docs/browser-open-log.txt && WD=$(mktemp -d) && mkdir -p $WD/w && for s in working done; do sed "s/__CLAUDE_STATUS__/$s/" while-you-wait/game/index.html > $WD/w/$( [ $s = working ] && echo index || echo done ).html; done && node tests/game.test.mjs $WD/w
```

## Notes

**Model substitution:** the guide uses Claude Code with a Claude subscription. I don't have a Claude account, so I ran the real Claude Code CLI (v2.1.335) headlessly and pointed it at a substitute model, either a local Ollama model or a free OpenRouter model, through the Anthropic-compatible API (`ANTHROPIC_BASE_URL`). Claude Code's skills, hooks, settings, and tools behave the same; only the model answering is different.  **Platform substitution:** the guide runs on macOS 15 with Ghostty and Safari. My box is headless Linux, so the opener is configurable (`WYW_OPENER`). The live runs used a stand-in that logs the page and screenshots it with headless Chrome (`tools/screenshot-browser.sh`). The game and hook code follow the guide's full-code reference rather than being generated live. I skipped the optional Intermission tour (installing jarrodwatts/intermission from its marketplace). The proof image is composed from the live session's open log and the screenshot taken at that moment, not a single screen capture.

---

Original project: <https://nextwork.ai/projects/82958509-1915-41b4-b96b-f90dacfe953f> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod/blob/main/docs/verification.txt):

```text
$ /workspace/nextwork-portfolio/tools-node/cc/node_modules/.bin/claude plugin validate ./while-you-wait | tail -1 && CLAUDE=/workspace/nextwork-portfolio/tools-node/cc/node_modules/.bin/claude bash package.sh >/dev/null && test -s while-you-wait.zip && grep -q 'FRIEND TEST OK' docs/friend-test.txt && grep -c opened docs/browser-open-log.txt && WD=$(mktemp -d) && mkdir -p $WD/w && for s in working done; do sed "s/__CLAUDE_STATUS__/$s/" while-you-wait/game/index.html > $WD/w/$( [ $s = working ] && echo index || echo done ).html; done && node tests/game.test.mjs $WD/w

✔ Validation passed
2
ok working page shows Claude is working
ok two finished phrases score 2 and set best 2
ok a wrong character turns the field pink
best after relaunch: 2 stored: 2
ok best score survives closing and relaunching the browser (localStorage)
ok done page: banner shown, input disabled
GAME OK

[exit code 0]
```

