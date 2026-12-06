# Lab 2A · TS60

Open the [SRS cell](../../../Entorn_TS60.cell). Load one application at a time, with its data files and the [io library](io/io.pjx) from the same project.

| Level | Application | Setup and result |
| --- | --- | --- |
| 1 | [Lab2A_L1](Lab2A_L1/Lab2A_L1.pjx) | Load one part into each ramp. The robot places both parts in the matrix. |
| 2 | [Lab2A_L2](Lab2A_L2/Lab2A_L2.pjx) | Load four parts into each ramp. The robot alternates between the ramps and fills the matrix. |
| 3 | [Lab2A_L3](Lab2A_L3/Lab2A_L3.pjx) | Load mixed parts into the feed tower. The program feeds and sorts them until the robot has placed four parts of each material. |

`Lab2A`, `Lab2A_new`, and `Lab2A_Physical` are earlier versions.

## Operating mode and simulation

Check `simulation` in the loaded application's **Data** view before pressing **Start**. With `true`, change the simulated inputs in the running emulator. With `false`, `physicalIO` reads and writes the actual I/O. Stop and restart the application to switch modes.

- **All levels:** Start with `partOnTool=false`. At step 60, set it to `true` to confirm pickup. At step 70, set it back to `false` to confirm release.
- **L3 only:** Start with `partAtClass=false` and `partAtRamp=false`. At step 20, set `partIsMetal` to `true` for metal or `false` for non-metal, then set `partAtClass=true`. At step 40, after the barrier pulse, set `partAtRamp=true`. At step 50, clear both `partAtClass` and `partAtRamp` for the next part. If the row for that material is full, the cycle continues without picking up the part.
- Follow the MCP messages and `cycleStep`. Sensor waits have no timeout.

## I/O and restarting

The suction tool uses `bIn0` for part detection, `bOut0` for vacuum, and `bOut1` for blow-off. L3 adds `bIn1` (part at the classifier), `bIn2` (metal detection), `bIn4` (part passing the ramp sensor), `bOut2` (conveyor), `bOut3` and `bOut4` (diverters), and `bOut5` (barrier, 0 closes and 1 opens).

Stop cancels motion, turns off blow-off, and leaves the vacuum command unchanged. In L3 it also stops the conveyor and closes the barrier. After an interrupted cycle, clear any remaining parts and empty the matrix before restarting. The program starts again from the first destinations.

If SRS still has an older copy loaded, reload the full project from disk, including the PJX, DTX, and PGX files. Run **VAL3 → Check Syntax** before testing the reloaded version. On the first run with the physical robot, check the paths with the MCP speed override at 10%.
