# Play Music on Alexa with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 📝 Documented only |
| **Repo** | [nextwork-play-music-on-alexa-with-claude-code](https://github.com/SFitz911/nextwork-play-music-on-alexa-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/a97c5e17-9ddd-4877-9010-d3139742389a) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Play Music on Alexa with Claude Code](https://nextwork.ai/projects/a97c5e17-9ddd-4877-9010-d3139742389a) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a private Alexa skill that streams your MP3s from R2 with Lambda.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 📝 Documented only. This project needs physical hardware; Amazon developer, AWS and Cloudflare R2 accounts; Claude Code, which needs a signed-in Anthropic (Claude) account, which I can't use or create from this setup.

## Overview

Build a private Alexa skill that streams your MP3s from R2 with Lambda. This repo documents the project and the plan to complete it. Nothing here claims to have been run.

**The guide's goals:**

- A searchable music catalog that shows the title and artist from each of your three tracks.
- A private library that denies unsigned browser access. A short-lived signed link unlocks one track for playback.
- A working Echo demonstration that starts an owned song from a title, artist, or shuffle request.
- Secret Mission: Use AudioPlayer.PlaybackNearlyFinished to queue another random track without making the bucket public.

## Skills & tools

Alexa Skills Kit, AWS Lambda, Cloudflare R2

## What I built

- `PLAN.md`: the guide's steps as a checklist.
- This README: what the project covers, what it needs, and why it isn't done yet.

## Steps (following the NextWork guide)

1. Set Up Your Mac and Accounts
2. Build Your Private R2 Library
3. Verify Expiring Access
4. Build the Alexa Voice Model
5. Deploy and Play Your Music

## How to run

Nothing to run yet. Work through `PLAN.md` once the requirements above are available.

## Detailed plan

_Same content as [`PLAN.md`](https://github.com/SFitz911/nextwork-play-music-on-alexa-with-claude-code/blob/main/PLAN.md), inlined so this README is the complete documentation._

Guide: <https://nextwork.ai/projects/a97c5e17-9ddd-4877-9010-d3139742389a>

This is the step list from the NextWork guide, as a checklist to work through once the requirements in the README are in place.

### Step 1: Set Up Your Mac and Accounts

- [ ] Create the four accounts required for development and deployment.
- [ ] Install Node.js and Claude Code on your Mac.
- [ ] Create the project files and install their dependencies.
- [ ] Create or upgrade your Claude account through the official Claude pricing page .
- [ ] Create your Cloudflare account through the official Cloudflare registration page .
- [ ] Enable R2 from your Cloudflare dashboard.
- [ ] Create your AWS account through the official AWS registration page .
- [ ] Register a free Amazon developer account through the official Amazon developer registration page .

### Step 2: Build Your Private R2 Library

- [ ] Create a private R2 Standard bucket for your music library.
- [ ] Separate uploader access from the read-only access reserved for playback.
- [ ] Turn three tagged MP3 files into a cataloged private library.
- [ ] Return to the Cloudflare dashboard from your account setup.
- [ ] Select R2 in the dashboard navigation.
- [ ] Start creating a bucket from the R2 overview.
- [ ] Enter alexa-private-jukebox as the bucket name.
- [ ] Choose Standard as the storage class.

### Step 3: Verify Expiring Access

- [ ] Trace how the security check creates temporary access without exposing the R2 secret.
- [ ] Compare unsigned access with fresh signed access and expired signed access.
- [ ] Reconfirm that the R2 bucket has no public route.
- [ ] Return to the Claude Code session that already has private-alexa-jukebox open.
- [ ] Ask Claude Code to trace how src/security-check.mjs loads the local R2 credentials.
- [ ] Ask Claude Code to explain how GetObjectCommand limits the signed request to one object.
- [ ] Ask Claude Code to identify the expiry configured by { expiresIn: 1 }.
- [ ] The script reads the uploader credentials from config.local.json so it can sign the request on your Mac.

### Step 4: Build the Alexa Voice Model

- [ ] Create the English (US) Private Jukebox custom skill.
- [ ] Configure the interaction model with Audio Player enabled.
- [ ] Prove the model recognizes title, artist, or shuffle requests.
- [ ] Return to the Alexa Developer Console in your browser.
- [ ] Click Create Skill.
- [ ] Enter Private Jukebox in the skill name field.
- [ ] Select English (US) as the primary locale.
- [ ] Select Custom under the model options.

### Step 5: Deploy and Play Your Music

- [ ] Create a deployable Lambda function from your existing package.
- [ ] Connect the skill through a verified Lambda trigger and endpoint.
- [ ] Play your owned music by title, artist, and shuffle request.
- [ ] Return to the Terminal panel in your private-alexa-jukebox folder.
- [ ] Create the Lambda deployment archive by running this command:
- [ ] The package-lambda script switches into the lambda/ folder before creating the archive.
- [ ] That location places index.mjs at the archive root.
- [ ] The archive also includes the pinned dependencies from node_modules/.

### Step 6: Secret mission

- [ ] Follow this step in the guide.

## What isn't done, and why

This portfolio was built on a headless machine, without creating new accounts or signing in to outside services. It also needs an Echo device and my own MP3s.

`PLAN.md` turns the guide into a step-by-step checklist, so the project can be finished later in the right environment.

---

Original project: <https://nextwork.ai/projects/a97c5e17-9ddd-4877-9010-d3139742389a> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
