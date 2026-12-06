# Set Up Hermes Agent for Free

| | |
|---|---|
| **Category** | AI Agents & MCP |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-set-up-hermes-agent-for-free](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/f1f2d67d-98f8-44a3-966f-45d6515d43c5) |
| **Proof** | Official NextWork write-up: [web](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/f1f2d67d-98f8-44a3-966f-45d6515d43c5) · [PDF](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free/blob/main/proof/set-up-hermes-agent-for-free.pdf) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Set Up Hermes Agent for Free](https://nextwork.ai/projects/f1f2d67d-98f8-44a3-966f-45d6515d43c5) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › AI Agents & MCP  
**Status:** ✅ Completed

**Proof:** Official NextWork write-up: [web](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/f1f2d67d-98f8-44a3-966f-45d6515d43c5) · [PDF](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free/blob/main/proof/set-up-hermes-agent-for-free.pdf)

## Overview

I used a self-hosted AI agent (Hermes Agent) connected to a free model on OpenRouter and asked it, in one prompt, to build a Pomodoro timer as a single offline HTML file. `index.html` is exactly what the agent wrote, unedited. `docs/hermes-transcript.txt` is the agent's reply, and the tests drive the app in headless Chrome to prove it works.

## Summary

Hermes Agent, running on a free OpenRouter model, built the Pomodoro app from one prompt. A headless browser test confirms the app works. The secret mission (texting the agent from a phone) isn't done.

The checks behind this are in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free/blob/main/docs/verification.txt).

## Skills & tools

AI agents, Hermes Agent, OpenRouter, Prompting, HTML/CSS/JS, Playwright

## What I built

- `index.html`: the Pomodoro app written by the agent (25/5-minute timers, start/pause/reset, a progress ring, a Web Audio beep, and a session counter), with no dependencies.
- `PROMPT.md`: the exact prompt.
- `docs/hermes-transcript.txt`: the agent's final answer (the proof).
- `docs/screenshot.png` and `docs/running.png`: headless-Chrome screenshots, idle and counting down.
- `tests/pomodoro.test.mjs`: a browser test of start, pause, reset, and the break tab, plus checks for no external dependencies.

## How to run

```bash
# open the app
xdg-open index.html            # or just double-click it

# re-run the browser test (needs Node 18+ and Chrome)
npm install && npm test

# reproduce with your own agent
hermes chat -q "$(cat PROMPT.md)" --yolo
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free/blob/main/docs/verification.txt).

```bash
npm install --silent --no-audit --no-fund >/dev/null 2>&1 && node tests/pomodoro.test.mjs
```

## Notes

Hermes Agent v0.23 was already installed on my machine and set to the free `nvidia/nemotron-3-ultra-550b-a55b:free` model on OpenRouter (free tier, no spend). The model choice and API key stay in Hermes's own config and aren't in this repo. The secret mission (messaging the agent from a phone through the Hermes gateway) is not done.

---

Original project: <https://nextwork.ai/projects/f1f2d67d-98f8-44a3-966f-45d6515d43c5> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free/blob/main/docs/verification.txt):

```text
$ npm install --silent --no-audit --no-fund >/dev/null 2>&1 && node tests/pomodoro.test.mjs

PASS: no external scripts, styles or CDNs
PASS: uses the Web Audio API for the alert
PASS: starts at 25:00
PASS: counts down after Start (24:58)
PASS: Pause freezes the timer (24:58)
PASS: Reset returns to 25:00
PASS: Break tab is 5:00
ALL CHECKS PASSED

[exit code 0]
```

