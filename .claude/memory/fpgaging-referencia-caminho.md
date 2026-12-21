---
name: fpgaging-referencia-caminho
description: The current FPGAging reference project is in C:\Users\Public\Documents\Altium\FPGAging; the copy in C:\repositorio_remoto\FPGAging is outdated
metadata:
  node_type: memory
  type: reference
  originSessionId: 066a62dc-535d-4689-9a3f-31e25ed2bdcc
  modified: 2026-12-07T17:12:14.000Z
---

The current version of the reference project FPGAging is the Altium 365 workspace copy at `C:\Users\Public\Documents\Altium\FPGAging`. On 2026-12-07 its last commit was 67f5002, from 2026-01-08. It is read-only: copy files to the scratchpad before parsing them.

`C:\repositorio_remoto\FPGAging` is an old checkout. Its HEAD 550b384 is from 2025-03-18, and it lacks later circuits such as the DSC1123 oscillator in DDR4_VREF. Do not use it as the reference.

**Why:** on 2026-12-07 I said the DSC1123DI2-100.0000 wasn't in FPGAging because I searched the old checkout, and the user had to correct me.

**How to apply:** for any comparison with FPGAging (circuits, placement, nets), read from the Public\Documents path. See [[placement-por-sheet-referencia]].
