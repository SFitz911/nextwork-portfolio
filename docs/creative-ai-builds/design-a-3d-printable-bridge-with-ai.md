# Design a 3D-Printable Bridge with AI

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-design-a-3d-printable-bridge-with-ai](https://github.com/SFitz911/nextwork-design-a-3d-printable-bridge-with-ai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Design a 3D-Printable Bridge with AI](https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Use Claude and CAD tools to design and slice a modular truss bridge.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. The full constraint loop ran with real CAD and slicing tools on Linux, using the guide's brief, `concept.scad` and five-bay `bridge.scad`. OpenSCAD 2021.01 exports every part. The 609.6 mm one-piece concept fails the 180 mm build volume: the slicer reports all objects outside the print volume and produces no G-code. The 10 panels, 10 crossbeams and the fit coupon fit on six plates. I sliced them with PrusaSlicer 2.9 under an A1-mini-like PLA 0.20 mm profile: 257.8 g, 6.68 h, so build volume, mass and time all PASS, and the 100 lb load stays explicitly unverified. Secret mission: the 0.28 mm preset saves 10.6% time with all limits still passing. Bambu Studio and Claude Code aren't available here, so their roles are substituted.

## Overview

A bridge can look sturdy on screen and still be impossible to print. This project starts from a written brief (609.6 mm span, 180³ mm build volume, <500 g PLA, <18 h), shows the one-piece concept failing the plate, splits it into five flat-printing truss bays, and lets slicer evidence decide. The 100-pound load is labelled as an untested target throughout.

**The guide's goals:**

- A one-piece bridge concept that makes the 609.6 mm span visibly too large for the target printer plate.
- A modular bridge assembly you can preview as five connected bays and export as flat-printing panels, crossbeams, and a fit-clearance coupon.
- A pass/fail constraint report covering part fit, total filament mass, and estimated print time while keeping the 100-pound target explicitly unverified.
- Secret Mission: Compare a coarser slicing preset and measure whether it cuts estimated print time by at least 10% without breaking the mass or build-volume limits.

## Skills & tools

OpenSCAD, Parametric CAD, 3D printing / slicing, PrusaSlicer CLI, Engineering constraints, Python

## What I built

- `bridge-brief.md`, `concept.scad`, `bridge.scad`: the guide's brief and reference CAD (part selectors `preview`, `start_panel`, `middle_panel`, `end_panel`, `crossbeam`, `coupon`; 0.3 mm fit clearance; panels exported flat).
- `tools/export_all.sh` → `stl/`: OpenSCAD 2021.01 CLI exports. `tools/fit_check.py` → `docs/fit-check.txt`: the concept is 609.6 × 80 × 65 mm (FAIL). Every printable part fits (largest is the start panel at 129.9 × 65 × 8 mm).
- Build-volume failure: `docs/build-volume-failure.png` (the concept against the 180 mm cube) and `docs/build-volume-failure.txt` (slicer: "All objects are outside of the print volume", no G-code).
- `plates.scad` + `tools/slice_plates.sh`: six plates (start, 3× middle, end panel pairs; 10 crossbeams + coupon) laid out on the 180 × 180 mm bed and sliced with PrusaSlicer 2.9.2's CLI using `slicer/a1mini-pla-0.20.ini`, an approximation of Bambu's A1 mini 0.4 / PLA Basic / 0.20 mm Standard profile. `tools/report.py` also checks every extrusion move stays inside the bed.
- `docs/constraint-report-0.20.md`: per-plate grams and times, totals of 257.75 g and 6h 41m, build volume PASS, < 500 g PASS, < 18 h PASS, and 100 lb UNVERIFIED. Every limit passed, so the guide's optional parameter revision (member_width / chord_width / truss_height / panel_count) wasn't needed.
- Secret mission (`tools/compare_presets.py` → `docs/secret-mission-coarser-preset.md`): the same six plate STLs at 0.28 mm take 5.98 h vs 6.68 h, a **10.6% saving (target ≥ 10%) → PASS**. Mass rose 7.2% to 276.3 g, still under 500 g.
- `docs/form-reasoning.md`: the brief's truss-vs-arch reasoning and failure locations (written by the build agent; a local 3B model's attempt looped and misstated the brief, so I didn't use it). `docs/assembly-preview.png` and `docs/plate1-panels.png` are OpenSCAD renders.

## Steps (following the NextWork guide)

1. Set Up Your Mac Design Lab
2. Create the One-Piece Bridge Concept
3. Expose the Build-Volume Failure
4. Create Printable Bridge Parts
5. Audit the Manufacturing Constraints

## How to run

```bash
bash tools/export_all.sh                                   # OpenSCAD → stl/
python3 tools/fit_check.py stl/*.stl
bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini slices/baseline-0.20
bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini slices/coarse-0.28 --layer-height 0.28
python3 tools/compare_presets.py slices/baseline-0.20 slices/coarse-0.28
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-design-a-3d-printable-bridge-with-ai/blob/main/docs/verification.txt).

```bash
rm -rf plates && bash tools/export_all.sh >/dev/null && python3 tools/fit_check.py stl/start_panel.stl stl/middle_panel.stl stl/end_panel.stl stl/crossbeam.stl stl/fit_coupon.stl && bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini /tmp/bridge-verify-020 | tail -5 && bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini /tmp/bridge-verify-028 --layer-height 0.28 >/dev/null && python3 tools/compare_presets.py /tmp/bridge-verify-020 /tmp/bridge-verify-028 | tail -2 && rm -rf plates stl/preview.stl /tmp/bridge-verify-0*
```

## What isn't done, and why

The guide runs on a Mac: Claude Code writes the reasoning and CAD, Bambu Studio 2.9.1 slices for the Bambu Lab A1 mini, and its plate screenshot is the evidence. Here the CAD is the guide's reference code and the build agent wrote the reasoning, because local models can't drive Claude Code through the build. Slicing uses PrusaSlicer 2.9.2's CLI with a hand-built A1-mini-like profile (180³ mm bed, 0.4 mm nozzle, PLA, 0.20 mm, Bambu-like speeds and accelerations). Absolute grams and hours will differ from Bambu Studio's estimates, though the margins (258 g vs 500 g, 6.7 h vs 18 h) are wide. Nothing was printed or load-tested.

---

Original project: <https://nextwork.ai/projects/8d7f8497-594a-41ac-bcdc-56433c04d7e5> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-design-a-3d-printable-bridge-with-ai/blob/main/docs/verification.txt):

```text
$ rm -rf plates && bash tools/export_all.sh >/dev/null && python3 tools/fit_check.py stl/start_panel.stl stl/middle_panel.stl stl/end_panel.stl stl/crossbeam.stl stl/fit_coupon.stl && bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini /tmp/bridge-verify-020 | tail -5 && bash tools/slice_plates.sh slicer/a1mini-pla-0.20.ini /tmp/bridge-verify-028 --layer-height 0.28 >/dev/null && python3 tools/compare_presets.py /tmp/bridge-verify-020 /tmp/bridge-verify-028 | tail -2 && rm -rf plates stl/preview.stl /tmp/bridge-verify-0*

part                 X mm     Y mm     Z mm  volume cm3  fits 180^3 as exported
start_panel         129.9     65.0      8.0       35.44  PASS
middle_panel        129.4     65.0      8.0       34.89  PASS
end_panel           121.4     65.0      8.0       34.37  PASS
crossbeam            10.0     80.0     10.0        7.18  PASS
fit_coupon           60.0     20.0      6.0        4.78  PASS
printable parts all fit: PASS

- build volume: **PASS**
- mass < 500 g: **PASS**
- time < 18 h: **PASS**
- 100-pound centered load: **UNVERIFIED target** (slicing proves manufacturability only; physical, supervised load testing is required before any capacity claim).
Time saving: 10.6% (target >= 10%). Mass change: +7.2%.
Secret mission verdict: **PASS**. Geometry unchanged: the same six plate STLs were sliced; only layer height changed.

[exit code 0]
```

