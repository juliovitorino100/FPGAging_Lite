---
name: vccint-1v-intencional
description: "VCCINT/VCCBRAM at 1.00 V (R109 = 31.6k on U100 VSEL) is intentional, for overvoltage aging; do not report it as an error or propose changing it"
metadata:
  type: project
---

U100 (TPS546A24A) is strapped by R109 = 31.6k to 1.00 V, while the FPGA (XCSU35P) nominal is 0.85 V and the VCCBRAM/VCCINT_IO absolute maximum is 0.98 V (DS930).

**Why:** the board ages the FPGA by raising its voltage; software adjusts it later. On 2026-12-23 the owner confirmed this twice, after being told about the absolute maximum and that U100 starts before the MCU can lower the voltage.

**How to apply:** keep R109 as is and do not raise it again in reviews. The net name VCCINT_1V is right; the "0.85V" texts on sheet 03 and VCC.xlsx are the FPGA nominal.
