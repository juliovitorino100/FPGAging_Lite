---
name: folgas-jlcpcb
description: "Fab is JLCPCB; 2026-12-23 clearances applied by script (plane 8/12 mil, GND pours 6, guide holes 10, VCCBRAM_1V widened) and CSKB SDA/SCL swap; what is still open"
metadata:
  type: project
---

Fabricator: JLCPCB (owner, 2026-12-23). Its minimums: via hole to inner copper 0.20 mm, PTH hole to inner copper 0.30 mm, via hole to track 0.20 mm, NPTH to copper 0.20 mm.

**Applied 2026-12-23** (saved 17:33; previous version in `PCB1.PcbDoc.bak-antes-folgas-jlcpcb`):
- Rules: PlaneClearance 8 mil (IsVia), PlaneClearance_PinoPassante 12 mil (Not IsVia), Clearance_2 6 mil on pours P048/P049, Clearance_FuroGuia 10 mil on J701/J800.
- VCCBRAM_1V outline on Int5 widened, or it splits in 3 at 8 mil.
- CSKB I2C swapped on sheet 09 and PCB (saved): J901.41 = SDA, 43 = SCL, 21 = SCL, 23 = SDA.

**Open:** 138 vias at 0.177 mm from tracks (wait for JLCPCB review); GND pour P048 on Top now connects Direct to vias (PolygonConnect_3 covers P048+P049, PolygonConnect_2 only IsSMTPin); owner stitched 591 GND vias and saved on 2026-12-23 17:33 (DRC: 0 shorts, 0 un-routed); the 30 leftover islands were removed by script with RemoveDead (unsaved when written); D900 bypass NP907 (0805, NP) and flash pull-ups R232 2.4k / R233, R234 4.7k added 2026-12-23 on sheets 04/09 (saved) and PCB (unsaved when written); never use USB with NP907 fitted and CSKB connected; buy SIA436DJ for Q901; footprints checked against vendor drawings on 2026-12-23, no error found (report section 5b lists the ones without a drawing: FT232H, MT25Q, 93LC56B, AD8628, REF31xx, SRAM, ESQ-126, LEDs, J700/J900). Full list in `00 - DOCUMENTS/RELATORIO_REVISAO_GERAL.md`.

**Solder paste (2026-12-23):** the owner caught missing paste on SC70-6L_VIS pins and an undivided thermal pad on U200; a full audit also found U206 corner pads without paste. Fixed on the PCB and PcbLib. Always check paste/mask apertures (Pads6 paste expansion plus Top/Bottom Paste regions), not only copper, when reviewing footprints.

**Script lessons:**
- Clearance rules scoped with `IsNamedPolygon` are ignored by the pour; use `InNamedPolygon`.
- `IPCB_Rule.Priority` is read-only (pauses the script); new rules enter at priority 1.
- `SD.DoFileSave('')` saves; `SD.SetModified(True)` on a SchDoc does not raise the flag.
- After changing `P.Net` by script, stale connection lines are saved inside the PcbDoc (Connections6) and survive a reopen; they look like an unselectable, net-less link on the pad. Remove the eConnectionObject items with RemovePCBObject, then save and reopen; AnalyzeNet only gives the right answer after the reopen.
- PCB `Component.Replicate` copies only the shell: replicate each child primitive and add it to both component and board. Set SourceUniqueId = `\\<sch UniqueId>` and SourceHierarchicalPath so the ECO stays clean.
- A new polygon does not pour where an existing GND pour already sits: place temporary fills with the net, repour GND, delete the fills, pour the new polygon, repour GND.
- Test on a copy of the PcbDoc first and parse the saved copy.

Related: [[planos-power-int1-int5]] [[altium-script-placement]] [[vccint-1v-intencional]]
