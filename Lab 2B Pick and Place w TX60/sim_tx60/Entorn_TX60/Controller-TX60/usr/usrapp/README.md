# Lab 2B · TX60

Open the [SRS cell](../../../Entorn_TX60.cell). Load one application at a time, with its data files and the [io library](io/io.pjx) from the same project.

| Level | Application | Setup and result |
| --- | --- | --- |
| 1 | [Lab2B_L1](Lab2B_L1/Lab2B_L1.pjx) | Prepare one cylinder and put one piston in the first slot. The robot places the assembly on the final ramp. |
| 2 | [Lab2B_L2](Lab2B_L2/Lab2B_L2.pjx) | Load four pistons and empty the matrix. The program feeds the cylinders and places four assemblies. |
| 3 | [Lab2B_L3](Lab2B_L3/Lab2B_L3.pjx) | Leave gaps in the piston tray to test the search. The matrix advances by one slot per assembly, even when the robot skips an empty piston slot. |

`Lab2B_L2_Draft` is an earlier version with untaught piston pickup poses. Use `Lab2B_L2` for Level 2.

## Operating mode and simulation

Check `simulation` in the loaded application's **Data** view before pressing **Start**. With `true`, the arm moves in the emulator, you set the sensor inputs by hand, and the program uses delays in place of gripper commands. With `false`, the program reads the actual inputs and operates the gripper and, in L2 and L3, the feeder. Stop and restart the application to switch modes.

- **L1:** At step 10, set `cylinderPresent=true` to signal that a cylinder is ready.
- **L2 and L3:** Start with `feederRetracted=true`, `feederExtended=false`, and `cylinderPresent=false`. At step 11, set `feederExtended=true` and `feederRetracted=false`. At step 12, reverse both values. At step 13, set `cylinderPresent=true`. At step 21, set it back to `false` after pickup. If a cylinder is already present at the start of the cycle, the program skips steps 11 and 12.
- **L3 only, step 41:** Set `pistonPresent` for the slot being checked, then set `pistonChecked=true`. Confirm every slot, including empty ones. The program clears `pistonChecked` at each check. If all four slots are empty, the robot withdraws, prompts for a refill, and scans again after 2 seconds.
- Follow the MCP messages and `cycleStep`. Sensor waits have no timeout.

## I/O and restarting

`bIn2` detects a cylinder at the pickup point. L2 and L3 use `bIn14` and `bIn15` to confirm that the feeder is extended or retracted, and `bOut10` to control it. In L3, `bIn0` detects whether a piston is in front of `tTip`. Both `tTip` and `tLateral` use the same gripper, controlled by `open()` and `close()` through `io:valve1[0]`.

Stop cancels motion and leaves the gripper in its current state. In L2 and L3 it commands the feeder to retract if physical I/O was ready. The robot does not return to `jStart` automatically. Before restarting an interrupted cycle, check for a part in the gripper, clear the assembly station, and empty the matrix. The counter resets to zero.

If SRS still has an older copy loaded, reload the PJX and its complete folder from disk. If a reference is missing, recover the project and the io library from the same revision. Run **VAL3 → Check Syntax** and, on the first run with the physical robot, check the paths with the MCP speed override at 10%.
