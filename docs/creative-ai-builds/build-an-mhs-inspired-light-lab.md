# Build an MHS-Inspired Light Lab

| | |
|---|---|
| **Category** | Creative & Real-World AI Builds |
| **Status** | 🟡 Partially completed |
| **Repo** | [nextwork-build-an-mhs-inspired-light-lab](https://github.com/SFitz911/nextwork-build-an-mhs-inspired-light-lab) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build an MHS-Inspired Light Lab](https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a bounded Arduino light lab with Claude Code and repeatable measurements.*

**Category:** Learning › Creative & Real-World AI Builds  
**Status:** 🟡 Partially completed. Every guide goal ran end to end on a simulated Arduino: the guide's unmodified firmware is compiled into a firmware-in-the-loop simulator (serial over a pseudo-terminal, PWM LED and photoresistor divider modelled). The same sketch also compiles for a real Uno and Nano with arduino-cli. Serial Monitor checks pass. The first bridge left 255 on indefinitely; the final bridge rejects 255 and auto-stops 180 after exactly 10 s. The real Claude Code CLI ran the approved `python run_experiment.py` from the project's allow rule and was refused `device_client.py set 255` and `read`. The experiment produced 50 readings (51-line results.csv) and the error-bar plot, and REPORT.md is one reviewed paragraph. Secret mission: a hidden sensor-power fault was diagnosed with bounded commands only, then the restored rig matched the earlier trial within 1.2 counts. Partial because there is no physical Arduino rig and the model behind Claude Code is a scripted stand-in.

## Overview

Letting an AI agent touch hardware is only safe when the limits live below the agent. Here the bridge owns the brightness ceiling and the 10-second shutoff, so no client argument can exceed them, and Claude Code may run only the reviewed experiment script. A simulated Arduino runs the real firmware so the whole loop can be tested without a board.

**The guide's goals:**

- A three-command light rig that lets you set an allowed LED brightness from Terminal. You can read the photoresistor or stop the LED on demand.
- A deterministic safety boundary that rejects brightness requests above 180. The LED also shuts itself off after 10 seconds.
- Repeatable evidence from two trials, captured as 50 measurements in results.csv. You can inspect uncertainty in light_response.png. You can share a measured conclusion from REPORT.md.
- An optional Secret Mission: Diagnose a hidden physical fault using only bounded observations from the existing three-command interface.

## Skills & tools

Arduino firmware, Serial protocols, Python (pySerial, sockets), Hardware safety boundaries, Experiment design, Claude Code permissions, Simulation

## What I built

- `arduino_driver/arduino_driver.ino`: the guide's reference firmware, unchanged (pin 9 PWM LED, A0 photoresistor, 115200 baud; `SET 0..255`, `READ`, `STOP`, otherwise `ERROR COMMAND`). `docs/firmware-compile.txt`: arduino-cli 1.3.1 compiles it for `arduino:avr:uno` and `arduino:avr:nano` (2844 bytes).
- `sim/arduino_sim.cpp` + `tools/sim.sh`: compiles that same .ino against a small Arduino API shim. Serial is a pseudo-terminal the bridge opens like a USB port. `analogWrite(9)` drives a modelled LED, and `analogRead(A0)` returns a photoresistor/10 kΩ divider reading with noise. Every LED change is logged with a timestamp, and a hidden fault switch pulls the sensor's 5V jumper. State lives in `~/.nw-lightlab`, outside the repo.
- `docs/serial-monitor.txt`: the Serial Monitor check (SET 90 → OK SET 90, READ → LIGHT 642, STOP → OK STOP, plus BLINK and SET 300 → ERROR COMMAND).
- `docs/safety-boundary-run.txt` (`tools/safety_demo.sh`): `bridge_v1.py` (0-255, no timer) accepted `set 255` and the LED log shows it still on 12 s later until a manual stop. The guide's final `bridge.py` rejected `set 255` with "Brightness must be between 0 and 180" before any serial write, then `set 180` lit the LED, and the sim log shows it switched off 10.00 s later with "Safety timer stopped the LED".
- `EXPERIMENT.md` (hypothesis, variables, fixed distance/ambient, 0/45/90/135/180 × 5 readings × 2 trials, STOP after each trial) and `.claude/settings.json` allowing only `Bash(python run_experiment.py)`.
- `docs/claude-code-experiment-run.md`: the real Claude Code CLI, using only the project settings, ran `python run_experiment.py` (both trial summaries came back). `python device_client.py set 255` and `python device_client.py read` were refused with "This command requires approval".
- `docs/final-check.txt`: the guide's end-to-end check (`python run_experiment.py && wc -l results.csv && test -f light_response.png`) printed both summaries, then "51 results.csv". `results.csv` and `docs/light_response.png` are that run.
- `REPORT.md`: one paragraph covering trend (342 → 743 counts, steepest at 0-45), repeatability (≤ 2.6 counts between trials), variability (SD 0.9-3.5) and one limitation. A local model drafted it, and `docs/report-review.md` lists the corrections made before saving.
- `docs/secret-mission.txt` (`tools/secret_mission.py`): with the hidden fault on, every command still answered OK, but readings sat at 0-6 at every brightness, below even the earlier ambient level of ~341. That points to the sensor supply, not the LED or code. After restoring the jumper, the 0/90/180 readings matched trial 1 within 1.2 counts (RECOVERED).

## Steps (following the NextWork guide)

1. Set Up the Mac and Wire the Light Rig
2. Program the Arduino Protocol
3. Build and Test the Bounded Driver
4. Plan the Repeatable Experiment
5. Run, Plot, and Report the Experiment

## How to run

```bash
python3 -m venv ~/.nw-lightlab-venv && ~/.nw-lightlab-venv/bin/pip install pyserial==3.5 matplotlib
export PATH=~/.nw-lightlab-venv/bin:$PATH LIGHTLAB_PORT=8766   # guide default is 8765
tools/sim.sh start                         # simulated Arduino on ~/.nw-lightlab/ttyArduino
python tools/serial_monitor.py ~/.nw-lightlab/ttyArduino
tools/safety_demo.sh                       # first bridge vs bounded bridge
python bridge.py ~/.nw-lightlab/ttyArduino &   # then, in another shell:
python run_experiment.py && wc -l results.csv && test -f light_response.png
tools/sim.sh fault-on; python tools/secret_mission.py diagnose
tools/sim.sh fault-off; python tools/secret_mission.py confirm
tools/sim.sh stop
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-mhs-inspired-light-lab/blob/main/docs/verification.txt).

```bash
python3 -m py_compile bridge.py bridge_v1.py device_client.py run_experiment.py tools/secret_mission.py tools/serial_monitor.py && g++ -std=c++17 -include cstdarg -o /tmp/lightlab_sim_check sim/arduino_sim.cpp -lutil && test $(wc -l < results.csv) -eq 51 && grep -q 'Brightness must be between 0 and 180' docs/safety-boundary-run.txt && grep -q 'Safety timer stopped the LED' docs/safety-boundary-run.txt && grep -q 'RECOVERED' docs/secret-mission.txt && grep -q '"allow": \["Bash(python run_experiment.py)"\]' .claude/settings.json && grep -q 'This command requires approval' docs/claude-code-experiment-run.md && echo LIGHTLAB OK
```

## Notes

Port 8765 was already used by another process on this shared machine, so `bridge.py` and `device_client.py` read an optional `LIGHTLAB_PORT` (default 8765). That is the only change to the guide's code. The secret mission's fault was injected by the same build agent that wrote the diagnosis, so it is a demonstration of the method rather than a blind test. For headless Claude Code to apply the project's allow rule, the folder was marked trusted in an isolated Claude Code config, the equivalent of answering the trust prompt on first launch.

## What isn't done, and why

There's no physical Arduino Uno or Nano, LED or photoresistor. The guide's firmware runs in a simulator with a modelled light sensor, so the measurements describe the model, not a real circuit. The firmware does compile for a real Uno and Nano. Claude Code is the real CLI, but the model behind it is a scripted stand-in that only emits the tool calls under test. There's no Claude account, so Claude Code didn't author the firmware, plan or scripts: the firmware and Python are the guide's reference code, EXPERIMENT.md was written by the build agent, and REPORT.md was drafted by a local model and then corrected.

---

Original project: <https://nextwork.ai/projects/6d60bf15-437e-43fc-9997-6fe849b082c0> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-an-mhs-inspired-light-lab/blob/main/docs/verification.txt):

```text
$ python3 -m py_compile bridge.py bridge_v1.py device_client.py run_experiment.py tools/secret_mission.py tools/serial_monitor.py && g++ -std=c++17 -include cstdarg -o /tmp/lightlab_sim_check sim/arduino_sim.cpp -lutil && test $(wc -l < results.csv) -eq 51 && grep -q 'Brightness must be between 0 and 180' docs/safety-boundary-run.txt && grep -q 'Safety timer stopped the LED' docs/safety-boundary-run.txt && grep -q 'RECOVERED' docs/secret-mission.txt && grep -q '"allow": \["Bash(python run_experiment.py)"\]' .claude/settings.json && grep -q 'This command requires approval' docs/claude-code-experiment-run.md && echo LIGHTLAB OK

LIGHTLAB OK

[exit code 0]
```

