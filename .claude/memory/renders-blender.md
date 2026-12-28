---
name: renders-blender
description: "2026-12-28: board renders made in Blender 5.3 (KeyShot 2023 GPU mode crashes); final image set, models kept out of Git, Cycles speed gotchas, owner's taste"
metadata:
  type: project
---

Realistic renders of the board, made by script in Blender 5.3.1 (Cycles, OptiX on the GTX 1660 SUPER, driver 621.47). KeyShot 2023.3 GPU mode crashed with a CUDA misaligned address on driver 610.88; not retested on 621.47.

**Final set** in `07 - 3D/renders`: `cenario1_*_v2` (white, 6 cameras), `cenario2_*_v6` (in hand), `cenario3_*_v2` (bench). Older versions there are drafts, not in Git.

**Not in Git:** `07 - 3D/PCB1.obj` (205 MB, over GitHub's 100 MB limit; re-export from Altium) and `07 - 3D/modelos/` (Keysight MSOX6000A and 34970A STEP, Blender human base meshes, `hand1.OBJ`; the licence of `hand1.OBJ` was not checked). The .blend scenes and scripts were only in a session temp folder.

**Gotchas:**
- The OBJ is in cm. Flip the normals of Solder_Top and Solder_Bottom, or the mask renders as a mirror.
- Join the ~1,700 board objects, and add a second tiny object sharing the mesh whenever the board is rotated. Otherwise Cycles bakes the rotation into the vertices and goes from 0.03 s to 8 s per sample.
- One GPU render at a time (6 GB VRAM).
- STEP to Blender: `cascadio` (plus numpy) in a venv, giving GLB.

**Why:** the owner rejected the hand modelled by code and the generic instruments as artificial; a scanned hand and official Keysight models solved it.
**How to apply:** start from real scans or manufacturer CAD, not procedural shapes. Values on the instrument screens are illustrative, not measurements: say so in captions.
