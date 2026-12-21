---
name: proposta-flash-mcu
description: "2026-12-10 APPLIED: flash B602 moved from FPGA bank 68 to MCU OCTOSPI1, MCU at 3.3V, VCCO 66/67 on VCCO68_3.3V; C274 moved; saved, ECO clean"
metadata:
  node_type: memory
  type: project
  originSessionId: 69998434-2c5b-4a4c-82d1-c016f592820a
  modified: 2026-12-10T16:25:12.195Z
---

Doc: `00 - DOCUMENTS/FLASH_NO_MCU_3V3.md` (+ `FLASH_NO_MCU_ROTEAMENTO.png`). This reverses the 2026-12-04 decision VCC_MCU = 1.8 V in [[roteamento-mcu]].

**User decisions (2026-12-10):**
- MCU at 3.3 V; the FPGA banks stay the same.
- VCCO_66/67 join the **VCCO68_3.3V** net (after shunt R318), not 3.3V_FPGA directly.
- Apply to the schematic and the PCB.

**Applied (sheets saved by the user except 02; PCB left unsaved):**
- R217/R218 = 75k/24k (copied from R204/R206).
- B602 VCC, C600 and C601 moved to VCC_MCU.
- The FLASH harness block was copied from sheet 05 to sheet 07 with `Replicate` + MoveByXY(20,-490), which works for harness connectors with their children. The originals were then removed.
- OCTOSPI1 pins (verified in DS12023): PF10 CLK (AF3) G3, PC11 NCS (AF5) A9, PF8/PF9/PF7/PF6 IO0-IO3 (AF10) F1/G4/F5/F2.
- After the ECO, U201 F9/G9/A7/A8/H8/H9 were still on the FLASH_* nets; I cleared them by script.
- Ball F5 cannot take a via-in-pad, because MCU_A5 runs through it on Int4. That is why FLASH_IO2 runs on Top only.
- C274 (bank 0, 47 µF) sat on the F2 ball via (now VCCO_67) and was moved to the Bottom at (420.04, 1486.5), rot 180.
- Verified: 0 clearance violations and 0 net mismatches.

**Gotchas:**
- Changing parameter Text while iterating the component's parameters loops forever: Altium hung with no message and the user had to press Stop. Collect the parameters into a TInterfaceList first.
- Copying lines 1-37 of dump.pas left out the closing `End;`, which blocked every script until it was fixed.
- In this session the PcbDoc was not loaded: the dump has to call Client.OpenDocument('PCB', ...) first.

**2026-12-10 later:** everything saved and Update PCB clean after the PCB was reopened. The user then reworked the B602 side (vias in the B602 pads, shorter IO0/IO3/IO1, IO2 redrawn); still connected, with IO2 at exactly 4 mil from C712.2 near (1015,2402).
**Still open:** DRC; VCC.xlsx B12/B13 → 3.3; XDC LVCMOS33 on banks 66/67; firmware (FMC only after 3.3V_FPGA is up).

Tools: scratchpad `C:\Users\Vitorino\AppData\Local\Temp\claude\s\890311899824\scratchpad` (ping.pas, chk.py clearance checker, plan2.py/json, plot.py, schnet.py binary-SchDoc netlister).

Related: [[roteamento-mcu]] [[altium-script-placement]] [[altium-eco-stale-compile]]
