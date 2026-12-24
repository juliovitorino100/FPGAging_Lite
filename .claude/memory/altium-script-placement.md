---
name: altium-script-placement
description: "How to read PcbDoc with Python and apply placement in the open Altium via DelphiScript (paths, API gotchas)"
metadata:
  node_type: memory
  type: reference
  originSessionId: 40a57b6f-cac3-4169-80b2-d7ca16dc1f2b
  modified: 2026-12-10T18:05:59.814Z
---

- Python with olefile/pypdf: `C:\Users\Vitorino\AppData\Local\Python\pythoncore-3.14-64\python.exe` (the `python` on PATH is the Store stub and does not work).
- Altium AD24: `C:\Program Files\Altium\AD24\X2.EXE -RScriptingSystem:RunScript(ProjectName=<x>.PrjScr|ProcName=<x>.pas>Proc)` runs the script in the instance that is already open. A `ShowMessage` at the end leaves a modal open and blocks the next script; avoid it.
- Do not save from the script: the user reviews and saves (Ctrl+S). Back up the PcbDoc first (`*.bak-antes-...`).
- API: `C.Layer := eBottomLayer` flips correctly; set Layer → Rotation → `MoveToXY`. To move the designator, `C.Name.XLocation :=` **has no effect**; use `C.Name.MoveByXY(dx,dy)` in a second pass, after the component has been rotated.
- Binary PcbDoc: Pads6 subrecord5 = layer@0, net@3, comp@7, x,y@13 (1e-4 mil); Texts6 isDesignator = byte 41. Footprint on the bottom: local mirror is y→-y before rotation.

- The user works in the open Altium without saving (the PcbDoc on disk can be weeks old, without ECO). Read the **real state** with a DelphiScript dump (BoardIterator: COMP/PAD/TRK/ARC/TXT + BoardOutline), not the file.
- Silk check: 0402/0603/1210 footprints have a closed Top Overlay frame. The IHLP frame is open at the ends and the pads extend past it. Footprints can have free texts, such as the `*` pin-1 marker on the LQFN. Use pads+silk as the envelope.
- Standard designator: copy the font from R209.Name (Consolas, TrueType, size 20 ≈ 11 mil tall, 8.8 mil/char). Rows of 0402 parts at a 64 mil pitch (70 when there is a 0603) leave room for the text above each frame.
- Datasheet figures in PDF: no poppler; render the vector page with pypdf ContentStream + Pillow (handle the Form XObjects in `Do`).

- `PCBServer.GetCurrentPCBBoard` returns Nil when the active tab is a schematic: use `PCBServer.GetPCBBoardByPath('<full path>')`.
- IPCB_Text has **no** `Bold`/`Italic`, and `C.Name.Rotation:=R` gave "Wrong number of params" (2026-11-27). What works (verified 2026-11-27): `C.NameAutoPosition:=eAutoPos_Manual; T:IPCB_Text; T:=C.Name; T.BeginModify; T.UseTTFonts/FontName/Size/Width:=Ref.Name.*; T.Rotation:=<Integer>; T.EndModify;` then `T.MoveByXY(target - BoundingRectangle center)`, which lands exactly on target. Method: run placement → test labels on 2 components → apply the rest, with each script writing a log (`TStringList.SaveToFile` after each component) so you know how far it got.
- A runtime error leaves the script **paused in the debugger**: the Altium main instance reports "busy" and the next `X2.EXE -RRunScript` calls hang (each one leaves an orphan X2 process with an "Information… busy" dialog). It only resumes after Run » Stop (Ctrl+F3) **in the script editor** and after closing those dialogs. Do not inject keys/clicks into the screen: the user may be typing in another window. Ask the user.
- Unsaved changes are lost if Altium is closed. On 2026-12-02, Altium restarted before the Ctrl+S and sheet 09 disappeared. When the user says a placement 'did not happen', compare the X2 StartTime and the PcbDoc date with the time it was applied, and diff a new dump against `dump_before<N>.txt`. If nothing else changed, rerun the same .pas.

- Track creation via script (verified 2026-12-02, Altium 26.12.2 installed in the AD24 folder): `T:=PCBServer.PCBObjectFactory(eTrackObject,eNoDimension,eCreate_Default); T.X1..Y2:=B.XOrigin/YOrigin+MilsToCoord(..); T.Layer:=eMidLayer1; T.Width:=..; T.Net:=N; B.AddPCBObject(T);` works. Find the net with BoardIterator + `MkSet(eNetObject)`. **`PCBServer.SendMessageToRobots(B.I_ObjectAddress,c_Broadcast,PCBM_BoardRegisration,T.I_ObjectAddress)` pauses the script in the debugger with no message** (the track has already been added). Leave it out. Side effect: Ctrl+Z may not undo the tracks.
- Changing `P.Net`/`V.Net` or calling `B.RemovePCBObject` from a script leaves the net's internal member lists stale. The next Design » Update PCB fails with "Object reference not set to an instance of an object at 00007FF…" (seen 2026-12-10). Fix, confirmed by the user: save the PCB, close its tab and reopen it. After any script that changes nets or removes copper, tell the user to save and reopen the PCB before the ECO.
- Internal layer IDs in this project: Int1=eMidLayer1(2), Int3=eMidLayer2(3), Int4=eMidLayer3(4), Int6=eMidLayer4(5); planes Int2 GND=39, Int5 PWR=40. Dump coordinates are relative to the board origin (1325,1305) mil.
- Script project registered in Altium: `C:\Users\Vitorino\AppData\Local\Temp\claude\da9e6c9cbb29b5eb\f2938438-56b6-4267-8200-9ebc726ed416\scratchpad\Placer.PrjScr` (dump.pas/ping.pas/place6.pas). Since 2026-12-02 that dump.pas also writes the net on TRK/ARC and lo/hi layers on VIA, saving dump.txt in `...\Temp\claude\7c322dd7083ccc34\6c78eb17-1ca3-4fe4-b056-194836c4d21b\scratchpad` (change the SaveToFile path in a new session). If place6.pas is open in the Altium editor, ask the user to close the tab before running.

- Second machine (2026-12-21): Altium at `C:\Program Files\Altium\AD25\X2.exe` (26.12.2); `python` on PATH works (3.14, shapely/matplotlib, no olefile, so a small OLE reader has to be written).
- A script paused in the debugger can be stopped from the command line: `X2.EXE -REditScript:Stop` (verified 2026-12-21). No keys or clicks needed.
- ERC/netlist from memory: `GetWorkspace.DM_GetProjectFromPath(prj).DM_Compile`, then `DM_DocumentFlattened` (DM_Nets/DM_Pins) and `DM_Violations(i)` (DM_ErrorLevel, DM_DescriptorString, DM_DetailString; `DM_ErrorLevelString` does not exist).
- In a dump, assign the iterator object to a typed variable (IPCB_Track, IPCB_Via, IPCB_Pad) before reading X1/Size/etc. New nets: `PCBObjectFactory(eNetObject,...)` + `AddPCBObject`. New vias: `Replicate` an existing one, so tenting is kept.

Related: [[placement-por-sheet-referencia]] [[roteamento-sram]]

**Ratsnest after adding copper by script (2026-12-21):** `B.AddPCBObject` does not recompute connectivity, so connection lines stay on nets that are fully routed (31 stale lines on the user's screen; the DRC did not list them as un-routed). After adding or removing tracks/vias, run `B.AnalyzeNet(Net)` on every net touched, then `B.ViewManager_FullUpdate`, and check the leftovers by iterating `eConnectionObject`.
