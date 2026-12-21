---
name: roteamento-mcu
description: "MCU harness routing (U201 <-> U700, FMC): applied 2026-12-05 unsaved; MCU_WAIT removed; lessons (via vs bottom SMD pads, reserved word Out breaks every script)"
metadata:
  node_type: memory
  type: project
  originSessionId: e5ece069-71e1-46c6-9ea6-5e2073640d4b
  modified: 2026-12-05T03:55:47.991Z
---

Spec: `00 - DOCUMENTS/PROMPT_ROTEAMENTO_MCU.md`. Result: `00 - DOCUMENTS/PINAGEM_MCU_PROPOSTA.md/.png`.

**User decisions (2026-12-04):**
- MCU_WAIT removed from the harness (sheets 04 and 07) and from U201 AB8.
- VCC_MCU = 1.8 V.

**Applied 2026-12-05 ~00:50 (unsaved; the user must Ctrl+S sheet 04, sheet 07 and PCB1):**
- 42 nets: 21 on bank 66, 21 on bank 67.
- 0 vias, each net on a single layer: Top 12, Int3 13, Int4 6, Bottom 11.
- Verified in the live dump: 0 clearance violations.
- Script changes on sheet 04: labels and wires moved, titles updated.
- MCU_WAIT harness entries removed in 04 and 07. The .Harness files on disk still list MCU_WAIT until the user saves.
- `pinagem_fpga_io.txt` updated.
- An empty MCU_WAIT net object remains in the PCB.

**Lessons:**
- Check every new via-in-pad against the **Bottom SMD pads** under the BGA, not only against other vias. Five vias landed on C274/C277/C267 and had to be rerouted.
- Altium compiles every .pas in Placer.PrjScr. A compile error in any one of them, such as a parameter named `Out` (reserved word), blocks every script, ping included, with no log. The symptom is an orphan X2 process and an error dialog for the user to close.
- Harness entries live in the SchDoc `Additional` stream. `Connector.RemoveSchObject(Entry)` works, and `E.Name` gives the entry name.

**Tools:** scratchpad `C:\Users\Vitorino\AppData\Local\Temp\claude\s\828388587373\scratchpad\m\` (router.py, fixbad.py, check.py, verify.py, finalchk.py, gendelta.py) and `...\sch\` (schdump/place6_sch*.pas). Final solution: r3.json.

**2026-12-15 SI/timing review** (`00 - DOCUMENTS/ANALISE_BARRAMENTO_MCU_FPGA.md`):
- The user re-routed after 2026-12-05. A1=F1, A5=L4, A20=J3, UB=J1; PCB and sheet 04 agree, but `pinagem_fpga_io.txt` still has the old pins.
- Lengths are 542-1019 mil and the max skew is 104 ps. No length matching is needed, and the user was told so.
- 4 mil traces measure 59 ohm on Int3/Int4 and 71 ohm on Top/Bottom (2D FD solver).
- Open: the Int1/Int5 PWR planes have no net, and they are the reference for the Top and Int4 bus traces.
- Stacked Int3/Int4 runs (A8/A11, 430 mil) are optional to fix.
- Binary track parser: Tracks6 rec = type,len,layer@0,net@3,x1..y2@13,w@29 (1e-4 mil, abs); Arcs6 w@41; Vias6 x@13,dia@21,hole@25,lo@29,hi@30.

Related: [[roteamento-sram]] [[altium-script-placement]]
