# Lab2A_L3 — Level 3 (Sim & Physical)

Unified VAL3 app (`Lab2A_L3.pjx`). Previous versions untouched.

## Setup & Modes

Set public boolean **`simulation`** before starting in SRS (restart required to switch; uses `toolDummy` with direct `bOut0`/`bOut1` vacuum/blow):

* **`true` (default):** Manual simulation. Toggle sensor bools manually; no physical pins written.
* **`false`:** Physical mode. `physicalIO` maps real I/O (`bOut0..5`). Do not touch sensor bools.

## Key Changes

* **Single loop (`pickAndPlace`):** Uses `wait()` only—no `watch()`, timeouts, edge detection, or drop/empty checks. Keeps `waitEndMove()`, kinematics, and row-overflow guards.
* **Continuous feeder (`bOut2`):** Runs from homing until 8 parts are placed (4/type, start with empty matrix) or STOP.
* **Timed gate:** Opens **0.2 s** and closes *before* waiting on `bIn4` (after a 0.5 s diverter delay) to dose one part at a time.

## Manual Simulation (`cycleStep`)

Set `partAtClass`, `partIsMetal`, `partAtRamp`, and `partOnTool` to **`false`** before starting:

* **20:** Set `partIsMetal` (`false`=red, `true`=metal), then `partAtClass = true` (part at classifier).
* **30:** Wait 0.5 s (diverters position).
* **40:** After 0.2 s gate pulse, set `partAtRamp = true` (part enters ramp).
* **50:** Set `partAtRamp = false` & `partAtClass = false` (part exits ramp).
* **60:** Set `partOnTool = true` and hold (part gripped).
* **70:** Set `partOnTool = false` (part released).
* **80 → 20:** Repeat until `cycleStep = 100` (done).

## Geometry & TODOs

* **Matrix:** Two taught references—`placePose[0]` (Row 1) and `placePose[4]` (Row 2: `J1=-77.39, J2=100.14, J3=8.89, J4=-353.18`)—offset by world `Y = -60 mm`/col, `Z + 50 mm` approach.
