---
name: schlib-pn-parameter
description: Every symbol saved to Schlib.SchLib must carry a parameter named PN holding the manufacturer part number
metadata:
  node_type: memory
  type: feedback
  originSessionId: bda3b9df-dee5-40ec-86be-f5ed402420f0
  modified: 2026-11-13T00:19:45.286Z
---

Whenever a symbol is added to `03 - LIBRARY/Schlib.SchLib` (FPGAging_Lite), the component must have a parameter with Name `PN` whose value is the manufacturer part number (e.g. `REF3012AIDBZR`).

**Why:** Julio stated this as a standing rule on 2026-11-12 after a REF3012 symbol was added with only Description and Comment. Existing library parts already follow it (e.g. the ferrite bead has `PN=BLM15HD182SN1D`).

**How to apply:** Add the `PN` parameter in the library symbol and in any instance of it placed on a sheet. My interpretation: hidden parameter is fine when the Comment already shows the part number (existing passives keep PN hidden).
