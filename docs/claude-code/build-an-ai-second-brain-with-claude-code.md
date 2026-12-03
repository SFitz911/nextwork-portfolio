# Build an AI Second Brain with Claude Code

| | |
|---|---|
| **Category** | Claude Code |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-build-an-ai-second-brain-with-claude-code](https://github.com/SFitz911/nextwork-build-an-ai-second-brain-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc) |
| **Proof** | [my NextWork write-up](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an AI Second Brain with Claude Code](https://nextwork.ai/projects/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Set up an AI-powered knowledge base using Karpathy's LLM Wiki pattern with Claude Code and Obsidian.*

**Category:** Learning › Claude Code  
**Status:** 📝 Documented only. This project needs Claude Code, which needs a signed-in Anthropic (Claude) account; Obsidian (desktop app), which I can't use or create from this setup.

**Proof:** [my write-up of this project on NextWork](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc)

## Overview

Set up an AI-powered knowledge base using Karpathy's LLM Wiki pattern with Claude Code and Obsidian. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 🗂️ A structured Obsidian vault with separate raw/ and wiki/ directories that keep your original sources untouched.
- 🤖 A CLAUDE.md schema plus a .claude/commands/ folder with four real Claude Code slash commands (/ingest, /query, /lint, /log).
- 🔗 A compiled wiki with cross-linked pages visible in Obsidian's graph view.
- ⚡ A working /ingest cycle that turns your raw notes into structured, cited wiki pages.
- 💎 Secret Mission: Put /query, /lint, and /log to work on your freshly ingested wiki.
- Part 1: You are here!

## Skills & tools

Claude Code, Obsidian, LLM Wiki pattern, Knowledge management

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Install Your Tools
2. Build Your Vault Architecture
3. Define Your Schema and Slash Commands
4. Export and Import Your Existing Data
5. Run Your First Ingest Cycle

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-build-an-ai-second-brain-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Install Your Tools

- [ ] Install Obsidian and create your vault.
- [ ] Install Claude Code and verify it's ready to use.
- [ ] Open Obsidian.
- [ ] Click the vault switcher in the bottom-left corner, then click Create new vault (or choose Open another vault → Create).
- [ ] Name your vault second-brain.
- [ ] Choose a location you'll remember, such as your Documents folder.
- [ ] Click Create.
- [ ] Go to obsidian.md/download .

### Step 2: Build Your Vault Architecture

- [ ] Ask Claude Code to scaffold your vault's folder structure.
- [ ] Verify the new folders appear in Obsidian.
- [ ] Open your terminal.
- [ ] Navigate to your vault folder.
- [ ] Start a new Claude Code session in your vault folder.
- [ ] First time using Claude Code? Follow the prompts to sign in with your Claude account.
- [ ] Claude Code will ask for permission to access this folder. Select 1. Yes, I trust this folder.
- [ ] Fill in the MY_SOURCES variable in the prompt below with the source categories you want inside raw/. Use short, folder-safe names separated by commas (for example: claude-exports, notion-exports, granola-exports). Claude will create a subfolder inside raw/ for each name you list.

### Step 3: Define Your Schema and Slash Commands

- [ ] A CLAUDE.md file at your vault root that describes the rules of the system. Claude Code auto-reads this file every session, so it becomes your system's constitution.
- [ ] A .claude/commands/ folder with one file per workflow (ingest.md, query.md, lint.md, log.md). Each file becomes a real Claude Code slash command: type /ingest and it runs, tab-complete and all.
- [ ] Ask Claude Code to generate a CLAUDE.md schema.
- [ ] Ask Claude Code to scaffold .claude/commands/ with four real slash commands.
- [ ] Test that your schema and commands work.
- [ ] Open your terminal.
- [ ] Navigate to your vault folder.
- [ ] Start a new Claude Code session.

### Step 4: Export and Import Your Existing Data

- [ ] Export your existing notes and conversations from the tools you use.
- [ ] Convert JSON exports to clean markdown using Claude Code.
- [ ] Verify your imported files in Obsidian.
- [ ] Open claude.ai in your browser.
- [ ] Click your initials in the lower-left corner.
- [ ] Select Settings.
- [ ] Navigate to Privacy.
- [ ] Click Export data.

### Step 5: Run Your First Ingest Cycle

- [ ] Run /ingest to process your raw sources.
- [ ] Explore the wiki pages Claude Code compiled.
- [ ] View your knowledge graph in Obsidian's Graph View.
- [ ] In Claude Code, type:
- [ ] When you're ready to compile the rest, type:
- [ ] Open wiki/index.md in Obsidian. This is the master catalog of every page Claude created.
- [ ] Open wiki/log.md to see a timestamped record of everything Claude did during the ingest.
- [ ] Browse through the wiki subfolders to explore what Claude compiled.

### Step 6: Secret mission

- [ ] Use /query to synthesise an answer from your wiki.
- [ ] Use /lint to health-check the wiki and fix any issues.
- [ ] Use /log to capture a thought that isn't worth a full source.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. Obsidian is a desktop GUI app.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/3c934ac2-caa3-544c-bccb-a3aa89b1a1cc> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
