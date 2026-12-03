# Audit Your Home Network with Claude Code

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-audit-your-home-network-with-claude-code](https://github.com/SFitz911/nextwork-audit-your-home-network-with-claude-code) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Audit Your Home Network with Claude Code](https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a privacy-conscious CLI that audits your home gateway safely.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The guide's scanner.js (pinned systeminformation 5.33.19 and @runonflux/nat-upnp 2.2.0) ran unchanged against a lab home network built from two Linux network namespaces. A mock router provides telnet, an admin page, SSDP and a UPnP IGD with 2 mappings, and a fake nmcli reports Wi-Fi details. The safe-target refusal, sanitized report, three hardening changes, a before/after score of 20 → 39 and the secret-mission 30-minute watcher all ran. It's partial because it never touched a real home router, Claude Code was replaced by a local model (its explanation was reviewed and errors noted), Node 24 was used instead of the pinned 26.13.0, and Linux exposed a Wi-Fi classifier gap.

## Overview

A home router audit is only useful if it's safe to run and safe to share. This build keeps the scanner locked to the private default gateway, saves only redacted evidence, and proves a router change with a before/after score. It runs against a mock router in isolated network namespaces, so nothing real gets probed.

**The guide's goals:**

- Run a safe local scan that automatically selects the private default gateway and refuses public or user-supplied targets.
- Review privacy-safe evidence for local TCP reachability, UPnP mappings, Wi-Fi security, channel congestion, and encrypted DNS. See Unknown whenever the operating system or router withholds evidence.
- Use a sanitized before-and-after comparison to prove whether one router change improved a score or check state.
- Secret Mission: Add a watcher that reruns the audit every 30 minutes and reports only changed checks.

## Skills & tools

Node.js, systeminformation, UPnP / SSDP, Linux network namespaces, Privacy-preserving reporting, Change detection

## What I built

- `package.json`, `CLAUDE.md` (the guide's exact safety rules) and `scanner.js` (the guide's final full code, unchanged).
- `lab/lab.sh`: `up` creates namespaces `nwrouter` (192.168.50.1) and `nwclient` (192.168.50.23, default gateway .1) joined by a veth pair; `run` executes inside the client namespace with `lab/fakebin` first on PATH; `restart` and `down` too. `lab/mock_router.py` reads `lab/router_state.json` and listens on TCP 80, TCP 23 (when telnet is on), SSDP and a UPnP IGD on :5000 that answers only GetGenericPortMappingEntry; any other action gets fault 401. `lab/fakebin/nmcli` invents an SSID, BSSIDs and 5 neighbour APs.
- `docs/01-before-scan.txt`: score 20/100, coverage 80%, telnet HIGH, UPnP 2 mappings, `wpa-psk` HIGH, 3 APs on the channel. `docs/02-boundary-tests.txt`: a namespace whose gateway is the public 203.0.113.1 stops before probing, `--target 8.8.8.8` is ignored, and `--dns bogus` is rejected. `docs/upnp-actions-seen-by-router.txt` shows the router only ever received GetGenericPortMappingEntry.
- `tools/explain_local.py` → `docs/03-explanation-local-model.md` (qwen2.5:3b, given only sanitized-report.json and the guide's boundary prompt) and `docs/03b-explanation-review.md` (it asked for no identifiers; 3 errors noted).
- `docs/04-hardening-and-comparison.md` + `docs/04-after-scan.txt`: telnet off, WPA2/WPA3, channel Auto. The scanner's own comparison gives **20 → 39 (+19)**. UPnP was kept because its mappings are expected. It also documents the Linux security-string gap (`wpa-psk` is classed weak, `sae` is classed review).
- Secret mission: `watch.js` → `docs/05-watch-mode-run.txt`. It prints a baseline, stays silent while nothing changes, then raises one ALERT that lists only the changed checks (ports, wifi; score 20 → 39) after the lab router changed mid-run.

## Steps (following the NextWork guide)

1. Set Up Claude Code and Node.js
2. Build the Safe Gateway Probe
3. Add Network Evidence
4. Sanitize and Score Findings
5. Explain, Harden, and Rescan

## How to run

```bash
npm install
lab/lab.sh up                                   # needs sudo; creates the two namespaces + mock router
lab/lab.sh run node scanner.js --dns unknown    # before
cp lab/router_state.after.json lab/router_state.json && lab/lab.sh restart
lab/lab.sh run node scanner.js --dns unknown    # after: prints Before/after
WATCH_INTERVAL_MS=6000 WATCH_MAX_RUNS=5 lab/lab.sh run node watch.js --dns unknown
lab/lab.sh down
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-audit-your-home-network-with-claude-code/blob/main/docs/verification.txt).

```bash
python3 -c "import json,re,glob;b=json.load(open('docs/before-sanitized-report.json'));a=json.load(open('docs/after-sanitized-report.json'));assert b['score']['provisional']==20 and a['score']['provisional']==39 and a['comparison']['delta']==19;t=open('docs/02-boundary-tests.txt').read();assert t.count('exit=1')==2 and 'Audit stopped safely' in t;assert open('docs/upnp-actions-seen-by-router.txt').read().split()[1:]==['GetGenericPortMappingEntry'];w=open('docs/05-watch-mode-run.txt').read();assert 'Baseline' in w and w.count('ALERT')==1;bad=re.compile(r'LabHome|Neighbour|02:11:22|02:aa:|192\.168\.50\.(1|23|40|41)\b|MediaServer|GameConsole');assert not any(bad.search(open(f).read()) for f in glob.glob('docs/*.json')+glob.glob('docs/*scan.txt')+['sanitized-report.json','previous-sanitized-report.json']);print('HOMENET OK')"
```

## Notes

The lab network, SSIDs, BSSIDs and mappings are invented; no real network or router was scanned. scanner.js is the guide's code byte-for-byte. watch.js is my own code, since the guide gives none for the secret mission. lab.sh needs sudo for `ip netns`.

## What isn't done, and why

No real home router and no Wi-Fi hardware. The router is a namespace mock and Wi-Fi comes from a fake nmcli, so the three 'router changes' are lab state edits. Claude Code wasn't used: the explanation came from local qwen2.5:3b, and its errors are listed. Node 24.22.1 instead of the pinned 26.13.0 (npm EBADENGINE warning only). On Linux the guide's Wi-Fi classifier mislabels NetworkManager key-mgmt values (`sae` = WPA3 shows as 'review'); I documented this and didn't patch it.

---

Original project: <https://nextwork.ai/projects/a5e026da-ccaa-4458-b593-21e99b5e61d9> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-audit-your-home-network-with-claude-code/blob/main/docs/verification.txt):

```text
$ python3 -c "import json,re,glob;b=json.load(open('docs/before-sanitized-report.json'));a=json.load(open('docs/after-sanitized-report.json'));assert b['score']['provisional']==20 and a['score']['provisional']==39 and a['comparison']['delta']==19;t=open('docs/02-boundary-tests.txt').read();assert t.count('exit=1')==2 and 'Audit stopped safely' in t;assert open('docs/upnp-actions-seen-by-router.txt').read().split()[1:]==['GetGenericPortMappingEntry'];w=open('docs/05-watch-mode-run.txt').read();assert 'Baseline' in w and w.count('ALERT')==1;bad=re.compile(r'LabHome|Neighbour|02:11:22|02:aa:|192\.168\.50\.(1|23|40|41)\b|MediaServer|GameConsole');assert not any(bad.search(open(f).read()) for f in glob.glob('docs/*.json')+glob.glob('docs/*scan.txt')+['sanitized-report.json','previous-sanitized-report.json']);print('HOMENET OK')"

HOMENET OK

[exit code 0]
```

