# Design to Code: Paper + Claude Code via MCP

| | |
|---|---|
| **Category** | AI Agents & MCP |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-design-to-code-paper-plus-claude-code-via-mcp](https://github.com/SFitz911/nextwork-design-to-code-paper-plus-claude-code-via-mcp) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/c824d8fa-c5fe-58d7-96b0-6b955d6274e2) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Design to Code: Paper + Claude Code via MCP](https://nextwork.ai/projects/c824d8fa-c5fe-58d7-96b0-6b955d6274e2) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Turn a Paper design into a live React + Tailwind site using Claude Code over MCP.*

**Category:** Learning › AI Agents & MCP  
**Status:** 📝 Documented only. This project needs the Paper desktop design app; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Turn a Paper design into a live React + Tailwind site using Claude Code over MCP. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- 📄 A Paper design file with a full dashboard layout built on a real HTML/CSS canvas.
- 🔌 A working MCP connection between Claude Code and Paper for bidirectional design-to-code communication.
- 📊 Your design populated with real, researched AI trend data written directly onto the canvas by Claude Code.
- ⚛️ A production-ready React + Tailwind project generated from your Paper design.
- 💎 Secret Mission: Give Claude Code a red pen, prompt it to act as a senior product designer, critique your layout, and modify your existing elements directly on the canvas.

## Skills & tools

Paper, MCP, Claude Code, React, Tailwind

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Install Paper Desktop and Create Your Design File
2. Connect Claude Code to Paper via MCP
3. Build Your Dashboard Layout in Paper
4. Populate Your Design With Researched AI Trend Data
5. Generate a React + Tailwind Project From Your Design

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-design-to-code-paper-plus-claude-code-via-mcp/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/c824d8fa-c5fe-58d7-96b0-6b955d6274e2>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Install Paper Desktop and Create Your Design File

- [ ] Download and install Paper Desktop on your machine.
- [ ] Create your AI Skills Explorer design file.
- [ ] Explore Paper's canvas and spot how its layout properties map to CSS.
- [ ] Go to paper.design/downloads and download the installer for your operating system.
- [ ] Run the installer and follow the prompts. Paper's welcome page shows the install checklist, plus a Sign up link in the top-right nav.
- [ ] Click Sign up to create a free account, then sign in to Paper Desktop.
- [ ] Open Paper Desktop and make sure you're signed in.
- [ ] Check your version from the menu bar, Paper → About Paper. The MCP server ships in Paper 0.1 and later.

### Step 2: Connect Claude Code to Paper via MCP

- [ ] Install the Paper MCP plugin in Claude Code.
- [ ] Verify that Claude Code can see the Paper MCP server.
- [ ] Test bidirectional communication by creating an element on your canvas from a prompt.
- [ ] Open your terminal.
- [ ] Press Cmd+Space to open Spotlight, type Terminal, and press Enter (macOS).
- [ ] On Linux, press Ctrl+Alt+T or search for Terminal in your applications menu.
- [ ] Run this command to create a project folder on your Desktop, then move into it:
- [ ] Press the Windows key, type Terminal, and press Enter to open Windows Terminal (or launch PowerShell from the Start menu).

### Step 3: Build Your Dashboard Layout in Paper

- [ ] Create the main artboard with a header section using a flex layout.
- [ ] Build three skill category cards arranged in a horizontal row.
- [ ] Build the Trending AI Tools section by duplicating the header title and the skill cards row.
- [ ] Press F (or click the frame icon in the toolbar) - don't create a frame yet!
- [ ] Can you see the Frame section in the properties panel on the right?
- [ ] Expand Desktop, and select MacBook Pro 14″.
- [ ] Paper sets the dimensions to 1512x982 automatically, so you don't need to type anything in.
- [ ] With the frame selected, click Add flex in the properties panel (or press Shift+A) to turn on flex layout.

### Step 4: Populate Your Design With Researched AI Trend Data

- [ ] Populate skill cards with researched AI skill names, demand levels, and salary ranges.
- [ ] Fill the Trending AI Tools section with real tool names, descriptions, and categories.
- [ ] Review and polish the data-populated design for visual consistency.
- [ ] Make sure Paper Desktop is open with your AI Skills Explorer design file loaded.
- [ ] Switch to Claude Code in your terminal.
- [ ] Enter the following prompt:
- [ ] Keep an eye on your terminal to approve Claude when prompted.
- [ ] Switch to your Paper Desktop window and watch the canvas update.

### Step 5: Generate a React + Tailwind Project From Your Design

- [ ] Select your main artboard in Paper and confirm your project folder is ready in the terminal.
- [ ] Prompt Claude Code to generate a React + Tailwind project from your design.
- [ ] Run the dev server and compare your live site against your Paper design.
- [ ] In Paper Desktop, click the name tag in the top-left corner of your main 1512x982 artboard to select the entire design. You should see a blue outline around the whole thing.
- [ ] Switch to your terminal and confirm you're still inside ~/Desktop/ai-skills-explorer (from Step 2). If you're not, run cd ~/Desktop/ai-skills-explorer to move back in.
- [ ] Make sure Claude Code is running (claude) inside that folder.
- [ ] In Claude Code, enter the following prompt:
- [ ] Accept each file change when Claude Code asks for permission to create files.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. Paper Desktop is a GUI app, and my build machine is headless.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/c824d8fa-c5fe-58d7-96b0-6b955d6274e2> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
