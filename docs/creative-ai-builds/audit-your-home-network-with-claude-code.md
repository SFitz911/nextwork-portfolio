# Audit Your Home Network with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-audit-your-home-network-with-claude-code](https://github.com/SFitz911/nextwork-audit-your-home-network-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Audit Your Home Network with Claude Code](https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a privacy-conscious CLI that audits your home gateway safely.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account; physical hardware, which I can't use or create from this setup.

## Overview

Build a privacy-conscious CLI that audits your home gateway safely. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- Run a safe local scan that automatically selects the private default gateway and refuses public or user-supplied targets.
- Review privacy-safe evidence for local TCP reachability, UPnP mappings, Wi-Fi security, channel congestion, and encrypted DNS. See Unknown whenever the operating system or router withholds evidence.
- Use a sanitized before-and-after comparison to prove whether one router change improved a score or check state.
- Secret Mission: Add a watcher that reruns the audit every 30 minutes and reports only changed checks.

## Skills & tools

Network auditing, UPnP, Wi-Fi security, Claude Code

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Claude Code and Node.js
2. Build the Safe Gateway Probe
3. Add Network Evidence
4. Sanitize and Score Findings
5. Explain, Harden, and Rescan

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-audit-your-home-network-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Claude Code and Node.js

- [ ] Prepare the Node.js runtime.
- [ ] Sign in to Claude Code.
- [ ] Create the protected project workspace.
- [ ] Press Cmd+Space on macOS or the Windows key on Windows.
- [ ] Type Terminal on macOS or Windows PowerShell on Windows.
- [ ] Press Enter.
- [ ] Check the installed Node.js version by running this command:
- [ ] Visit the official Node.js download page .

### Step 2: Build the Safe Gateway Probe

- [ ] Lock the scanner to the private gateway detected by the operating system.
- [ ] Add connect-only checks for four local TCP ports.
- [ ] Run the probe to test what its local evidence can support.
- [ ] Return to the Claude Code session for the isp-visibility-checker workspace from earlier.
- [ ] Ask Claude Code to create scanner.js inside the isp-visibility-checker folder using the safety-boundary portion of the full-code reference below.
- [ ] Require the result from networkGatewayDefault() to be the scanner's only target.
- [ ] Require isPrivateGateway() to accept only valid private IPv4 gateway addresses.
- [ ] Require redactIPv4() to replace the final address segment with x.

### Step 3: Add Network Evidence

- [ ] Collect Wi-Fi security evidence without exposing household identifiers.
- [ ] List UPnP mappings through read-only methods.
- [ ] Produce a five-category audit with bounded DNS evidence.
- [ ] Switch back to the Claude Code session for the isp-visibility-checker workspace.
- [ ] Ask Claude to update scanner.js with the Wi-Fi evidence helpers from the project specification.
- [ ] Require collectWifi() to call wifiConnections().
- [ ] Require collectWifi() to call wifiNetworks().
- [ ] Require classifySecurity(value) to classify the reported security mode as strong, weak, review, or unknown.

### Step 4: Sanitize and Score Findings

- [ ] Centralize redaction before any report reaches the terminal or disk.
- [ ] Calculate a provisional score from the evidence the scanner could verify.
- [ ] Save sanitized current and previous reports for comparison.
- [ ] The detected gateway becomes <private-gateway>.
- [ ] A private address such as 192.168.1.25 becomes 192.168.1.x.
- [ ] A raw mapping description becomes a label such as <mapping-1>.
- [ ] SSIDs, BSSIDs, MAC addresses, device names, and complete private addresses stay outside the report object.
- [ ] Switch back to the Claude Code session for isp-visibility-checker.

### Step 5: Explain, Harden, and Rescan

- [ ] Explain the sanitized findings within the project's privacy boundary.
- [ ] Harden up to three confirmed findings with a router backup ready.
- [ ] Produce a sanitized before-and-after comparison with a fresh scan.
- [ ] Switch back to the terminal session already positioned inside isp-visibility-checker.
- [ ] Start a Claude Code session that uses the existing project safety rules by running this command:
- [ ] Give Claude the report boundary by pasting this prompt:
- [ ] Submit the prompt in Claude Code.
- [ ] Review Claude's explanation for the meaning of each finding.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

It needs physical hardware that isn't attached to my build machine (a headless Linux server). It audits my own home gateway and Wi-Fi, which aren't reachable from the build server.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
