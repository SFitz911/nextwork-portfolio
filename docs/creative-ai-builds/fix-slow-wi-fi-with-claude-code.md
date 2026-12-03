# Fix Slow Wi-Fi with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-fix-slow-wi-fi-with-claude-code](https://github.com/SFitz911/nextwork-fix-slow-wi-fi-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/991c3210-71aa-4e2e-a745-ea9081d0533a) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Fix Slow Wi-Fi with Claude Code](https://nextwork.ai/projects/991c3210-71aa-4e2e-a745-ea9081d0533a) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Measure and safely tune your router Wi-Fi with Claude Code.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Measure and safely tune your router Wi-Fi with Claude Code. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A repeatable speed meter that shows one large download result from networkQuality. Each measurement is added to wifi-results.csv for comparison.
- A backed-up router audit covering five Wi-Fi setting categories. You can review up to three low-risk proposals before any value changes.
- A before-and-after report that separates retained improvements from reverted experiments. Each retained setting includes the old value needed for manual rollback.
- Secret Mission: Repeat the controlled test where Wi-Fi feels worst to determine whether the remaining problem comes from configuration or coverage.

## Skills & tools

Wi-Fi tuning, Networking, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Claude Code and Chrome
2. Build Your Before-Speed Meter
3. Identify, Log In, and Back Up
4. Create Testable Wi-Fi Hypotheses
5. Change, Measure, Keep or Undo

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-fix-slow-wi-fi-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/991c3210-71aa-4e2e-a745-ea9081d0533a>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Claude Code and Chrome

- [ ] Meet Claude Code's macOS and account requirements.
- [ ] Install Claude Code inside a guarded workspace.
- [ ] Enable Claude in Chrome with session-only site access.
- [ ] Click the Apple menu in the upper-left corner of your screen.
- [ ] Choose About This Mac.
- [ ] Confirm the displayed macOS version is 13.0 or later.
- [ ] Stop here if the version is older than 13.0.
- [ ] Check whether your Anthropic account uses a direct Pro, Max, Ultra, Team, or Enterprise plan.

### Step 2: Build Your Before-Speed Meter

- [ ] Create a reviewed speed meter in Manual mode.
- [ ] Measure the Wi-Fi from the usual problem location.
- [ ] Confirm the baseline in a CSV log.
- [ ] Ask Claude to start wifi-meter.zsh with the block below:
- [ ] The label value names each measurement. It defaults to measurement when no label is supplied.
- [ ] The results_file value points to ./wifi-results.csv inside the current workspace.
- [ ] The networkQuality command measures the current connection under working conditions.
- [ ] The test_status check catches a failed test. It prevents that failed run from reaching the log.

### Step 3: Identify, Log In, and Back Up

- [ ] Identify your router from redacted photos using current manufacturer documentation.
- [ ] Store the router password through a private macOS prompt before entering it manually.
- [ ] Create a manufacturer backup plus a complete screenshot inventory with rollback values.
- [ ] Cover every Wi-Fi password on the router label.
- [ ] Cover every admin password on the router label.
- [ ] Cover every serial number on the router label.
- [ ] Cover every MAC address on the router label.
- [ ] Cover every QR code on the router label.

### Step 4: Create Testable Wi-Fi Hypotheses

- [ ] Record five current Wi-Fi setting categories in read-only mode.
- [ ] Compare each visible value with current Apple guidance plus exact manufacturer documentation.
- [ ] Create a ranked audit containing no more than three reversible candidates.
- [ ] Switch back to the Claude Code session in ~/wifi-fix.
- [ ] Tell Claude to use Claude in Chrome to inspect the visible Wi-Fi pages in read-only mode.
- [ ] Require Claude to record the currently visible band, channel, channel width, radio mode, plus transmit power.
- [ ] Tell Claude to leave security, SSID, Wi-Fi passwords, admin credentials, firmware, reset controls, plus reboot controls untouched.
- [ ] Ask Claude to report any unavailable field as unverified.

### Step 5: Change, Measure, Keep or Undo

- [ ] Test up to three candidates through separate approval loops.
- [ ] Keep only changes that produce a clear same-location improvement.
- [ ] Create a report covering every retained or reverted experiment.
- [ ] Confirm Manual mode remains active in the Claude Code session from earlier.
- [ ] Ask Claude to show the first ranked candidate from wifi-audit.md without applying it.
- [ ] Check that the proposal shows the setting name, old value, proposed value, evidence, expected effect, connection risk, and exact rollback value.
- [ ] Reject the candidate if any required detail or rollback route is missing.
- [ ] Save a fresh screenshot of the setting's current page in your screenshot inventory.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It needs admin access to my home router and a Wi-Fi client.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/991c3210-71aa-4e2e-a745-ea9081d0533a> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
