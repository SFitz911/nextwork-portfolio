# Automate Your AI Second Brain

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-automate-your-ai-second-brain](https://github.com/SFitz911/nextwork-automate-your-ai-second-brain) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/ca88d155-c925-508c-88eb-ef48455c1a98) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Automate Your AI Second Brain](https://nextwork.ai/projects/ca88d155-c925-508c-88eb-ef48455c1a98) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Turn your Obsidian vault into a daily operating system with Claude Code.*

**Category:** Learning › Claude Code  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account; Obsidian (desktop app); my personal data, which I can't use or create from this setup.

## Overview

Turn your Obsidian vault into a daily operating system with Claude Code. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🔐 A private GitHub repository backing up your vault with automatic syncing via the Obsidian Git plugin.
- 🔌 MCP Connectors linking Claude Code to your everyday tools like Google Calendar, Linear, and Notion.
- 🔄 A /pull-sources slash command that auto-ingests Claude Code sessions, Gmail, and Granola transcripts straight into your vault.
- ☀️ /briefing and /debrief slash commands that generate a personalized morning brief from your wiki, calendar, and priorities, then capture your day, update your wiki, and log progress each evening.
- 💎 Secret Mission: Schedule /briefing as a Cloud Routine so it runs every weekday morning on Anthropic's cloud and lands in your vault before you open your laptop.
- Part 1: Build an AI Second Brain with Claude Code
- Part 2: You are here!

## Skills & tools

Claude Code, Obsidian, Daily automation

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Get Your Vault Ready
2. Back Up and Connect Your Tools
3. Auto-Ingest Your Sources
4. Create Your Priorities Document
5. Build and Run Your Daily Loop

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-automate-your-ai-second-brain/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/ca88d155-c925-508c-88eb-ef48455c1a98>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Get Your Vault Ready

- [ ] Install Claude Code Desktop and sign in.
- [ ] Bring your Part 1 vault, or scaffold a new one with CLAUDE.md and four slash commands.
- [ ] Verify everything works by listing your slash commands.
- [ ] Open Claude.
- [ ] Sign in with your Claude account if you're not already.
- [ ] Go to claude.ai/download .
- [ ] Download the installer for your operating system.
- [ ] Open the downloaded .dmg file.

### Step 2: Back Up and Connect Your Tools

- [ ] Create a private GitHub repo and push your vault to it.
- [ ] Set up the Obsidian Git plugin for automatic 10-minute auto-sync.
- [ ] Connect at least one MCP Connector (Google Calendar, Linear, Notion, or other).
- [ ] Open your terminal and run:
- [ ] Install Homebrew if you don't already have it by following the instructions at brew.sh .
- [ ] Install Git with:
- [ ] Close and reopen your terminal, then re-run git --version to confirm.
- [ ] Download the installer from git-scm.com/download/win .

### Step 3: Auto-Ingest Your Sources

- [ ] Build a /pull-sources slash command that captures Claude Code sessions plus the tools you picked (Gmail, Granola, Linear, Notion, or others) into raw/.
- [ ] Triage what /pull-sources captured by skimming the one-line headers and deleting anything that doesn't belong in your wiki.
- [ ] Run /ingest on the survivors and confirm new material flows into wiki/.
- [ ] Open Claude Code Desktop with your second-brain vault selected.
- [ ] Paste this prompt into the chat and press Enter:
- [ ] Answer Claude Code's questions about your sources. It will confirm the locations, naming patterns, and frontmatter keys it plans to use.
- [ ] When Claude Code is ready to create the file, a permission dialog appears asking Allow Claude to write pull-sources.md?. Click Allow once (or Always allow if you plan to let Claude manage this file going forward).
- [ ] Open .claude/commands/pull-sources.md and skim the file. Obsidian hides the .claude/ folder by default (anything starting with a dot), so open it from your terminal instead:

### Step 4: Create Your Priorities Document

- [ ] Create priorities.md at the vault root with five sections: Projects, Areas, Resources, Archive, and Key People.
- [ ] Update CLAUDE.md to reference priorities.md so Claude reads it during every briefing and debrief.
- [ ] Open Claude Code Desktop with your second-brain vault.
- [ ] Paste this prompt into the chat:
- [ ] Answer Claude's follow-up questions honestly. Vague answers produce a vague file, so be specific. "Ship the v2 launch by Friday" gives Claude a concrete target. "Work on the product" gives Claude nothing.
- [ ] Approve the file creation when Claude proposes the final priorities.md.
- [ ] Open priorities.md in Obsidian and review all five sections. Edit anything directly in Obsidian if a priority is off.
- [ ] Back in Claude Code Desktop, paste this prompt:

### Step 5: Build and Run Your Daily Loop

- [ ] Build the /briefing slash command and run it.
- [ ] Build the /debrief slash command and run it in both interactive and quick modes.
- [ ] Run the full morning-to-evening loop and verify everything synced to GitHub.
- [ ] Open Claude Code Desktop.
- [ ] In the left sidebar, click the Code tab.
- [ ] Select Local as your environment, then click Select folder and pick your second-brain vault (for example, ~/Documents/second-brain). Click Open.
- [ ] Set the permission mode to Ask permissions.
- [ ] In the session toolbar above the prompt box, make sure worktree is NOT selected. You want the plain second-brain project active, not an isolated worktree copy, because this session will write a real file into your vault.

### Step 6: Secret mission

- [ ] Create a Cloud Routine that runs /briefing every weekday morning.
- [ ] Trigger it manually once and verify the briefing lands in your vault and on GitHub.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. It works on my own personal data and accounts, which I keep out of a public learning portfolio.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/ca88d155-c925-508c-88eb-ef48455c1a98> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
