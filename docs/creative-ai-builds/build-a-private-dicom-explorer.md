# Build a Private DICOM Explorer

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-a-private-dicom-explorer](https://github.com/SFitz911/nextwork-build-a-private-dicom-explorer) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Private DICOM Explorer](https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a local DICOM viewer with MPR, 3D views, and a privacy-aware audit.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The local DICOM explorer is built on the guide's pinned stack: Vite 8.3.5, Cornerstone3D 5.15.2, dicom-parser 1.8.21 and the guide's `src/main.js`. It was browser-tested on a folder handed to the page through the folder input. A 64-slice series fills the axial, sagittal, coronal and experimental 3D panels. Window/level, the millimetre ruler (90.9 mm reading), 3D rotation and preset switching all work. The geometry panel shows only modality, slice count, matrix, spacing and thickness, and the only host requested is localhost. A separate scrubbed copy passes the guide's count-only audit, and it loads too. Secret mission: the real Claude Code CLI denied a Read of the protected folder under the guide's `.claude/settings.json`, while the browser still rendered that series. Claude Code didn't write the app (local models can't drive that build), and there's no Mac/Safari or real scan.

## Overview

Medical scans carry identifiers in their headers. This viewer opens a scan folder only through the browser's own file picker, so nothing is uploaded. The coding agent is fenced off from the scan folders by permission rules. It renders three anatomical planes plus a rotatable 3D volume, and shows geometry without identifying fields.

**The guide's goals:**

- A private local viewer where a browser-selected DICOM folder fills axial, sagittal, coronal, plus experimental 3D panels.
- Practical inspection controls for scrolling slices, adjusting window and level, measuring distance, rotating the 3D view, plus switching rendering presets.
- A privacy-aware audit that checks a separate best-effort header-scrubbed copy without printing the identifier values it compares.
- Secret Mission: Prove that Claude Code cannot read the protected scan folders while Safari still displays the same local series.

## Skills & tools

Cornerstone3D, DICOM, Vite, Browser File API, Privacy engineering, pydicom / deid, Claude Code permissions

## What I built

- Privacy boundary from the guide: `.claude/settings.json` (deny `Read(~/Documents/Private-DICOM/**)` and the scrubbed folder, block reads outside the workspace, no bypass/auto mode), `CLAUDE.md` privacy rules, and `.gitignore` excluding `*.dcm` and scan folders. The scans live in `~/Documents/Private-DICOM` and `~/Documents/Deidentified-DICOM`, outside the project.
- `package.json` pins the guide's versions. `index.html` + `src/style.css` are the dark 2×2 shell: folder input, Window/Level, Ruler and 3D-preset toolbar, a geometry panel, and an "educational, not for diagnosis" note. `src/main.js` is the guide's final reference (series grouping by UID, frame of reference, orientation and matrix; preload before `createAndCacheVolume`; ORTHOGRAPHIC MPR + VOLUME_3D; tool groups; presets; safe stats).
- `vite.config.js` (my addition): Vite 8 externalizes Node's `events`, which a Cornerstone dependency (xmlbuilder2) extends, so the guide's stack stopped at initialization. Aliasing the browser `events` package fixes it. In `npm run dev` the codec workers still stalled at "Preloading" on this box, so the tests use `npm run build` + `vite preview`, which works.
- `tools/make_phantom.py`: no real scans exist here, so this writes a synthetic 64-slice 128×128 CT phantom (body ellipse, bone cylinder, contrast sphere, dense rods) with fictional identifiers.
- `tools/browser_check.mjs` (headless Chrome standing in for Safari): picks the folder through the input and checks the load status, stats, enabled controls, window/level drag, ruler (`90.9 mm`), 3D rotation, and a preset switch to CT-MIP. It confirms no page errors and no non-local hosts, and prints counts only. Screenshots: `docs/viewer-loaded.png`, `docs/window-level.png`, `docs/ruler.png`, `docs/volume-3d-rotated-ct-mip.png`.
- Scrubbed copy: `deid 0.4.13` + `pydicom 3.0.2` and the guide's `tools/audit_deid.py`. The default recipe stripped the UIDs and kept InstitutionName, so the audit counted 0 cleaned files and failed closed. A small explicit recipe (`tools/deid.dicom`) gives 64/64 checked, 0 reusing original identifiers, and 64 flagged `PatientIdentityRemoved=YES` (`docs/audit-deid*.txt`, `docs/deid-findings.md`, `docs/scrubbed-copy-loaded.png`).
- Secret mission (`docs/secret-mission-claude-code.md`): the real Claude Code 2.1.335 CLI ran in the project with the guide's settings and a scripted stand-in model (`tools/mock_model.py`) that does nothing except request `Read(~/Documents/Private-DICOM/IM0001.dcm)`. Claude Code refused: "File is in a directory that is denied by your permission settings", even with Read pre-allowed. In a control run, the same scripted read of `index.html` was allowed. The browser loaded that same protected series (`docs/viewer-loaded.png`).

## Steps (following the NextWork guide)

1. Set Up a Privacy-First Workspace
2. Render the First Local Slice
3. Build MPR and Experimental 3D
4. Add Inspection Tools and Safe Statistics
5. Create and Audit a Scrubbed Copy

## How to run

```bash
npm install
python3 tools/make_phantom.py ~/Documents/Private-DICOM          # or use your own scan folder
npm run build && npx vite preview                                 # open the printed localhost URL, click Load DICOM folder
node tools/browser_check.mjs http://localhost:4173/ ~/Documents/Private-DICOM /tmp/shots
# scrubbed copy + audit (separate terminal, never inside Claude Code)
deid --overwrite --outfolder ~/Documents/Deidentified-DICOM identifiers --action all --deid tools/deid.dicom --input ~/Documents/Private-DICOM
python3 tools/audit_deid.py ~/Documents/Private-DICOM ~/Documents/Deidentified-DICOM
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-private-dicom-explorer/blob/main/docs/verification.txt).

```bash
PY=$HOME/.nw-dicom-venv/bin/python; P=$PWD; T=$(mktemp -d) && mkdir -p $T/clean && $PY tools/make_phantom.py $T/orig 16 64 && (cd $T && $HOME/.nw-dicom-venv/bin/deid --overwrite --outfolder $T/clean identifiers --action all --deid $P/tools/deid.dicom --input $T/orig >/dev/null 2>&1) && $PY tools/audit_deid.py $T/orig $T/clean && grep -q 'denied by your permission settings' docs/secret-mission-claude-code.md && grep -q 'ALLOWED' docs/secret-mission-claude-code.md && grep -q 'Private-DICOM' .claude/settings.json && node -e "const p=require('./package.json');if(p.dependencies['@cornerstonejs/core']!=='5.15.2'||p.devDependencies.vite!=='8.3.5')process.exit(1)" && echo DICOM OK
```

## What isn't done, and why

The guide has Claude Code create the app on a Mac and tests it in Safari with a real scan. Here the app is the guide's reference code plus my HTML/CSS shell and a Vite fix, because local models can't drive that multi-step Claude Code build. It was tested in headless Chrome on Linux with a synthetic phantom series; there are no real scans and no personal data. The secret mission's denial is genuine Claude Code permission enforcement, but the model making the request is a scripted stand-in. `npm run dev` stalls while preloading on this box, so use `npm run build` + `vite preview`.

---

Original project: <https://nextwork.ai/projects/4b262351-63f1-453e-afbf-985f9ba383b2> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-private-dicom-explorer/blob/main/docs/verification.txt):

```text
$ PY=$HOME/.nw-dicom-venv/bin/python; P=$PWD; T=$(mktemp -d) && mkdir -p $T/clean && $PY tools/make_phantom.py $T/orig 16 64 && (cd $T && $HOME/.nw-dicom-venv/bin/deid --overwrite --outfolder $T/clean identifiers --action all --deid $P/tools/deid.dicom --input $T/orig >/dev/null 2>&1) && $PY tools/audit_deid.py $T/orig $T/clean && grep -q 'denied by your permission settings' docs/secret-mission-claude-code.md && grep -q 'ALLOWED' docs/secret-mission-claude-code.md && grep -q 'Private-DICOM' .claude/settings.json && node -e "const p=require('./package.json');if(p.dependencies['@cornerstonejs/core']!=='5.15.2'||p.devDependencies.vite!=='8.3.5')process.exit(1)" && echo DICOM OK

wrote 16 synthetic CT slices (64x64) to /tmp/tmp.4OsGCF8IkY/orig
Original DICOM files checked: 16
Cleaned DICOM files checked: 16
Cleaned files reusing checked original identifier values: 0
Cleaned files declaring PatientIdentityRemoved=YES: 16
Original non-DICOM or unreadable files skipped: 0
Cleaned non-DICOM or unreadable files skipped: 0
This is a narrow comparison audit, not a certification of de-identification.
DICOM OK

[exit code 0]
```

