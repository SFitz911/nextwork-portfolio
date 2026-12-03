# Create CNC Cut Files with Claude

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-create-cnc-cut-files-with-claude](https://github.com/SFitz911/nextwork-create-cnc-cut-files-with-claude) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/7e626517-fd2a-4dee-8eeb-e4d4ce40604e) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Create CNC Cut Files with Claude](https://nextwork.ai/projects/7e626517-fd2a-4dee-8eeb-e4d4ce40604e) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Turn a furniture reference into SVG and DXF quote drafts for a CNC-cut table.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. A parametric side table exports full-scale SVG and DXF quote drafts. Every part is checked to fit one 48 × 96 in sheet, and there's a parts list and the tight/target/loose fit coupon. 4 tests pass. The Claude-from-reference-image step isn't done.

## Overview

This is a flat-pack side table (two slotted legs that cross, plus a round top) described by parameters in inches. It's laid out on one 48 × 96 in sheet and exported as SVG and DXF for a shop quote. A small coupon lets the shop compare tight, target, and loose slot fits before cutting the full table.

**The guide's goals:**

- A rotatable table preview that lets you compare the simplified silhouette with your reference image.
- Full-scale SVG plus DXF quote drafts that you can download after confirming every part stays inside one 48 x 96 inch sheet.
- A shop-ready quote request supported by a parts list plus a three-picture assembly guide. It asks the shop to confirm the remaining manufacturing inputs.
- Secret Mission: Generate a three-slot coupon that lets the shop compare tight, target, and loose fits before cutting the full table.

## Skills & tools

CNC, DXF/SVG, Parametric design, Python, pytest

## What I built

- `table.py`: parts, sheet nesting, fit report, SVG/DXF writers (LWPOLYLINE on a CUT layer, inches), parts list, and coupon.
- `docs/table.svg`, `docs/table.dxf`, `docs/fit-coupon.dxf`, `docs/quote.json`: the generated drafts.
- `QUOTE-REQUEST.md`: what to ask the shop to confirm.
- `test_table.py`: 4 tests.

## Steps (following the NextWork guide)

1. Set Up the Fabrication Workspace
2. Create the Rotatable Table Preview
3. Generate the One-Sheet Cut Layout
4. Audit the Slots Against the Shop Process
5. Build the Quote Packet and Request a Quote

## How to run

```bash
pip install pytest
python table.py    # writes table.svg, table.dxf, fit-coupon.dxf, quote.json
pytest -q
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-create-cnc-cut-files-with-claude/blob/main/docs/verification.txt).

```bash
python3 table.py && mkdir -p docs && cp table.svg table.dxf fit-coupon.dxf quote.json docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider
```

## What isn't done, and why

The guide has Claude turn a furniture reference photo into the design and a rotatable 3D preview, and produce a three-picture assembly guide. I used no Claude account, so the silhouette is a simple parametric cross-leg table. There's no 3D preview or pictures, and no shop was contacted.

---

Original project: <https://nextwork.ai/projects/7e626517-fd2a-4dee-8eeb-e4d4ce40604e> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-create-cnc-cut-files-with-claude/blob/main/docs/verification.txt):

```text
$ python3 table.py && mkdir -p docs && cp table.svg table.dxf fit-coupon.dxf quote.json docs/ && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider

[
  {
    "part": "leg_A (slot from top)",
    "inside_sheet": true,
    "bbox_in": [
      16.0,
      22.0
    ]
  },
  {
    "part": "leg_B (slot from bottom)",
    "inside_sheet": true,
    "bbox_in": [
      16.0,
      22.0
    ]
  },
  {
    "part": "top (round)",
    "inside_sheet": true,
    "bbox_in": [
      20.0,
      20.0
    ]
  }
]
....                                                                     [100%]
4 passed in 0.02s

[exit code 0]
```

