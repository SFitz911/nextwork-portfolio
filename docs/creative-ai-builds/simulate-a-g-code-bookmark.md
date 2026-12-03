# Simulate a G-code Bookmark

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-simulate-a-g-code-bookmark](https://github.com/SFitz911/nextwork-simulate-a-g-code-bookmark) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/2f426b4f-76e6-484e-bbd7-ad65b56dc20d) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Simulate a G-code Bookmark](https://nextwork.ai/projects/2f426b4f-76e6-484e-bbd7-ad65b56dc20d) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Create and analyze a three-layer G-code bookmark with Claude Code and a browser.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. I wrote the G-code generator, analyzer, and browser replay viewer myself, and all 4 tests pass. The guide has Claude Code write and analyze them, and I didn't use Claude Code.

## Overview

I generate a bookmark-shaped print (two base layers plus a layer of five aligned star motifs) as G-code. The analyzer reports layers, travel vs extrusion, filament, time, and findings for PLA in an open chamber. A single-file browser viewer draws travel in gray and extrusion in color, and replays the toolhead move by move.

**The guide's goals:**

- See travel versus extrusion at a glance as gray moves sit beside colored paths in one viewer.
- Replay three layers move by move while the virtual toolhead traces five aligned motifs.
- Run visual analysis with PLA in an open chamber to inspect overlays plus finding cards.
- Secret Mission: Add a fourth layer that raises only the center motif.

## Skills & tools

G-code, 3D printing, Python, Canvas visualization, pytest

## What I built

- `generate.py`: Marlin-style G-code with perimeter, zig-zag infill, and five star motifs (`python generate.py 4` adds the secret-mission 4th layer, which raises only the center motif).
- `analyze.py`: per-layer travel/extrusion, filament length, time estimate, and finding cards.
- `viewer.html`: load a `.gcode` file, filter by layer, and press Replay to watch the virtual toolhead.
- `docs/viewer.png`: a headless-Chrome screenshot of the viewer.
- `test_gcode.py`: 4 tests.

## Steps (following the NextWork guide)

1. Set Up a Safe Simulation Workspace
2. Draw a Travel-Only Bookmark Frame
3. Turn Travels into Extrusion Paths
4. Build the Three-Layer Asanoha Pattern
5. Simulate and Analyze the Toolpath

## How to run

```bash
pip install pytest
python generate.py 3 bookmark.gcode && python analyze.py bookmark.gcode
xdg-open viewer.html   # then choose bookmark.gcode
pytest -q
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-simulate-a-g-code-bookmark/blob/main/docs/verification.txt).

```bash
python3 generate.py 3 bookmark.gcode && python3 analyze.py bookmark.gcode && python3 generate.py 4 bookmark-4layer.gcode && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider && python3 -c "import json;open('/tmp/gv.html','w').write(open('viewer.html').read().replace('<script>','<script>window.GCODE='+json.dumps(open('bookmark.gcode').read())+';',1))" && mkdir -p docs && node /workspace/nextwork-portfolio/tools-node/shot.mjs file:///tmp/gv.html docs/viewer.png
```

## What isn't done, and why

The guide's learning goal is driving Claude Code (a signed-in Anthropic account) to create and analyze the file. I wrote the generator, analyzer, and viewer by hand, so the outputs match the guide but the Claude Code workflow isn't practised here. The G-code is for simulation and isn't tuned for a real printer.

---

Original project: <https://nextwork.ai/projects/2f426b4f-76e6-484e-bbd7-ad65b56dc20d> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-simulate-a-g-code-bookmark/blob/main/docs/verification.txt):

```text
$ python3 generate.py 3 bookmark.gcode && python3 analyze.py bookmark.gcode && python3 generate.py 4 bookmark-4layer.gcode && PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH python -m pytest -q -p no:cacheprovider && python3 -c "import json;open('/tmp/gv.html','w').write(open('viewer.html').read().replace('<script>','<script>window.GCODE='+json.dumps(open('bookmark.gcode').read())+';',1))" && mkdir -p docs && node /workspace/nextwork-portfolio/tools-node/shot.mjs file:///tmp/gv.html docs/viewer.png

wrote bookmark.gcode (3 layers)
{
  "layers": 3,
  "extrude_mm": 8630.5,
  "travel_mm": 377.3,
  "filament_mm": 287.1,
  "est_minutes": 4.9,
  "max_z": 0.6,
  "findings": [
    {
      "level": "ok",
      "text": "PLA in an open chamber is the right pairing (no enclosure needed)."
    },
    {
      "level": "warn",
      "text": "Hotend 0 C is outside the usual PLA range 190-220 C."
    }
  ]
}
wrote bookmark-4layer.gcode (4 layers)
....                                                                     [100%]
4 passed in 0.01s
saved docs/viewer.png

[exit code 0]
```

