---
name: altium-eco-stale-compile
description: Sch objects removed by script (RemoveSchObject without robot message) stay in the compiled project; Update PCB then duplicates parts and merges nets
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6a1c168e-12a4-4d2c-93cd-045247b61faf
  modified: 2026-12-09T19:02:10.952Z
---

On 2026-12-09 a script swapped U206/R231 on sheet 05 with `D.RemoveSchObject(O)` only. The saved file was clean, but the ECO still saw the old objects: the PCB got two U206 and two R231 (old ones linked to deleted UniqueIDs), and the new pins merged into the old net name (FPGA_CLK100 instead of FPGA_CLK100_P). Same root cause as the earlier MCU_A18/MCU_D15 still on T3/V1 after ECO.

**Why:** the project compiler keeps its own registry; removals not broadcast stay "alive" until the document is reloaded.

**How to apply:** after removing sch objects by script, send `SchServer.RobotManager.SendMessage(D.I_ObjectAddress,c_BroadCast,SCHM_PrimitiveRegistration,O.I_ObjectAddress)` for each removed object, and before any Update PCB ask the user to save, close the sheet tab and reopen it from the Projects panel. Check the ECO list for duplicates before Execute.

Related: [[altium-script-placement]]
