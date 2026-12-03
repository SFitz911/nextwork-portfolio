# Rebuild a Street Problem in 3D

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-rebuild-a-street-problem-in-3d](https://github.com/SFitz911/nextwork-rebuild-a-street-problem-in-3d) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/4017b92b-66b3-4ab4-86f8-116faad9dc7d) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Rebuild a Street Problem in 3D](https://nextwork.ai/projects/4017b92b-66b3-4ab4-86f8-116faad9dc7d) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Turn safe observations into a cautious 3D evidence brief with Claude Code.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. Every guide goal ran on a synthetic street. Six rendered "photos" of a pothole with a hidden known size (620 × 410 × 55 mm), all taken from the footpath with the 30 cm ruler kept off the carriageway, replaced the iPhone photos. The single-value baseline (420/219/40 mm) was audited into ranges (470–720 / 340–670 / 20–100 mm, confidence Low) by measuring against the ruler with the observer's distance uncertainty. The guide's evidence builder shows the six-photo contact sheet. Its 3D model follows the range midpoints and changes when the depth range changes, and the three 30 km/h visuals drop 22.5/37.5/44 px. The one-page A4 landscape brief links Chicago's official CDOT/311 pothole page (not submitted) and retailer cost sources. Secret mission: a second reference (a 1 m rule) kept the length range, widened the width to 340–1170 mm and left confidence at Low. All final ranges contain the hidden truth; the baseline missed it by 27–47%. Partial because there's no real street, iPhone or Claude Desktop.

## Overview

One precise-looking number from a phone photo usually overstates what the photo shows. This build replaces guesses with ranges whose bounds are tied to specific photos and assumptions, and a confidence rating. A rendered street with a hidden true size makes it possible to check whether the ranges are honest, which a real pothole never allows.

**The guide's goals:**

- A six-photo evidence contact sheet that displays your safe street observations with cautious dimension ranges and a visible confidence rating.
- A responsive 3D model that changes shape when you update the estimated length, width, or depth range.
- Three illustrative 30 km/h demonstrations beside a printable one-page brief with source links and an official reporting URL.
- Secret Mission: A second independent scale reference that stress-tests whether your original ranges still deserve the same confidence.

## Skills & tools

Three.js, Photogrammetry basics, Uncertainty communication, Playwright, Source verification, Civic reporting

## What I built

- `tools/scene.html` + `tools/render_photos.mjs`: a Three.js street (road, kerb, footpath, lane line, drain grate) with a pothole of known size and gravel in it. It renders the guide's six views from footpath eye height (`photos/context-front.jpg` … `scale-reference.jpg`) and the secret mission's `scale-reference-2.jpg`. The scene contains no people or number plates.
- `docs/01-baseline-false-precision.md`: the single-value baseline (420 mm / 219 mm / 40 mm) and why it's false precision.
- `tools/measure.py` → `docs/02-audited-ranges.md`, `docs/measure-*.json`, `docs/measure-*-overlay.jpg`: it segments the pothole and the reference and measures their pixel extents. The scale accounts for the pothole being farther away than the ruler (line-of-sight, using the observer's rough standing distances) and for the viewing angle across the street. The result is length 470–720, width 340–670 and depth 20–100 mm (a visual bracket, not a measurement), with supporting photos, contradictions, missing scale and confidence Low.
- `index.html`: the guide's complete evidence builder (Three.js 0.187.0). `tools/run_brief.mjs` → `docs/evidence-brief-run.json`: the six-photo contact sheet, the model status ("595 mm long, 505 mm wide, 60 mm deep", changing to 90 mm deep when the depth range was raised), and the car/bicycle/scooter visuals (0.75/1.25/1.5 factors, measured drops of 22.5/37.5/44 px at the animation midpoint). It also exports `docs/evidence-brief.pdf` (1 A4 landscape page) plus screenshots.
- `docs/03-sources.md`: the City of Chicago "Pothole in the Street" page on chicago.gov (CDOT via CHI 311, not submitted), car repair at $20–$50 (Meineke), bicycle flat fix at $25 and scooter at $45–$125 (E-Z Rider, Chicago), and injury cost marked "Not quantified from an authoritative local source", all accessed 2026-12-02.
- Secret mission, `docs/04-secret-mission.md` → `docs/evidence-brief-revised.pdf`: the 1 m rule gives 570–940 / 540–1170 mm, so the length is kept, the width is widened and confidence stays Low. The ground-truth scoring table shows all final ranges contain the truth, while the baseline was 27–47% off.

## Steps (following the NextWork guide)

1. Set Up Claude Code and Your Safe Field Kit
2. Capture the Pothole and Expose False Precision
3. Replace Guesswork with Ranges and a 3D Model
4. Compare Three 30 km/h Vehicle Scenarios
5. Build the Evidence Brief and Find the Reporting Page

## How to run

```bash
# photos (needs Chrome + playwright-core):
node tools/render_photos.mjs; node tools/render_photos.mjs scale-reference-2
python tools/measure.py scale-reference      # needs numpy, scipy, pillow
python tools/measure.py scale-reference-2
node tools/run_brief.mjs docs/brief-values.json evidence-brief
node tools/run_brief.mjs docs/brief-values-revised.json evidence-brief-revised
# or just open index.html in a browser and load the six photos
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-rebuild-a-street-problem-in-3d/blob/main/docs/verification.txt).

```bash
python3 -c "import json;a=json.load(open('docs/evidence-brief-run.json'));b=json.load(open('docs/evidence-brief-revised-run.json'));assert not a['errors'] and a['photos_in_contact_sheet']==6;assert 'Model uses midpoint' in a['model_status_after'] and a['model_status_after']!=a['model_status_when_depth_raised'];assert [s['drop_px_at_midpoint'] for s in a['scenarios']]==[22.5,37.5,44];assert a['report']['report-length']=='470 to 720 mm' and b['report']['report-width']=='340 to 1170 mm';m=json.load(open('docs/measure-scale-reference.json'));assert m['length_mm'][0]<=620<=m['length_mm'][1] and m['width_mm'][0]<=410<=m['width_mm'][1]" && pdfinfo docs/evidence-brief.pdf | grep -q 'Pages: *1' && pdfinfo docs/evidence-brief-revised.pdf | grep -q 'Pages: *1' && grep -q 'chicago.gov' docs/03-sources.md && echo STREET OK
```

## Notes

Chicago is only an example for the authority lookup: the street is synthetic, so nothing was reported. Because the build agent also built the scene, the observer distance assumptions and the depth bracket were set knowing the true size. The ground-truth scoring is therefore a check of the method's arithmetic, not a blind test.

## What isn't done, and why

There's no real street defect, iPhone, AirDrop or Claude Desktop. The six photos are renders of a synthetic street, and the guide's Claude Code audit was replaced by a measurement script because the local vision model (qwen2.5vl:3b) was OOM-killed on this shared box. The guide's Step 2 starter page wasn't kept (the foundation and complete code are). PDFs came from headless Chrome rather than the Mac print dialog.

---

Original project: <https://nextwork.ai/projects/4017b92b-66b3-4ab4-86f8-116faad9dc7d> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-rebuild-a-street-problem-in-3d/blob/main/docs/verification.txt):

```text
$ python3 -c "import json;a=json.load(open('docs/evidence-brief-run.json'));b=json.load(open('docs/evidence-brief-revised-run.json'));assert not a['errors'] and a['photos_in_contact_sheet']==6;assert 'Model uses midpoint' in a['model_status_after'] and a['model_status_after']!=a['model_status_when_depth_raised'];assert [s['drop_px_at_midpoint'] for s in a['scenarios']]==[22.5,37.5,44];assert a['report']['report-length']=='470 to 720 mm' and b['report']['report-width']=='340 to 1170 mm';m=json.load(open('docs/measure-scale-reference.json'));assert m['length_mm'][0]<=620<=m['length_mm'][1] and m['width_mm'][0]<=410<=m['width_mm'][1]" && pdfinfo docs/evidence-brief.pdf | grep -q 'Pages: *1' && pdfinfo docs/evidence-brief-revised.pdf | grep -q 'Pages: *1' && grep -q 'chicago.gov' docs/03-sources.md && echo STREET OK

STREET OK

[exit code 0]
```

