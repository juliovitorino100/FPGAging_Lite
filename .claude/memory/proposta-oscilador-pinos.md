---
name: proposta-oscilador-pinos
description: "FPGA clock: DSC1123DI2-100.0000T LVDS on A10/A9 (applied 2026-12-09, U206/R231/C292 on Bottom); MCU_A18->U4, MCU_D15->V3 applied; open sweep findings"
metadata:
  node_type: memory
  type: project
  originSessionId: 6a1c168e-12a4-4d2c-93cd-045247b61faf
  modified: 2026-12-09T19:20:11.242Z
---

Doc: `00 - DOCUMENTS/PROPOSTA_OSCILADOR_E_PINOS.md`, section "Aplicado em 2026-12-09" (+ `OSCILADOR_APLICADO.png`).

- **Clock part is fixed by the user: DSC1123DI2-100.0000T** (already being purchased; no other part allowed). The DSC1001 CMOS version was applied and then replaced the same day.
- Wiring: LVDS_25 input on A10 (L22P_HDGC_68) / A9 (L22N), bank 68 HD at 3.3 V, DC-coupled, R231 100R external termination (HD has no DIFF_TERM). VOS 1.125-1.4 V vs VICM max 1.425 V: in spec, 25 mV margin; user asked about the AC-coupling/bias network from the reference — not needed (reference bank is 1.2 V), offered as optional.
- User chose U206 on the **Bottom** (top-side pin order crosses P/N). PCB: U206 (1240,1360.5) rot180, R231 (1160,1344.8) rot270 on the pair, C292 (1229.2,1440) rot180, via-in-pad at A10/A9, pair 6 mil on Bottom. Applied 2026-12-09 ~16:20, unsaved at that time.
- Schlib DSC1123 symbol had pins 4/5 swapped; fixed (4=CLK/OUT+, 5=/CLK) and PN=DSC1123DI2-100.0000T.
- Sweep findings still open: UART U901/U902 (VCCB 1.8V on 3.3V bank, DIR), CFG_FCS_B/D2/D3 pull-ups, PUDC_B high without SRAM_CS/WE pull-ups, R225 10k.
- Gotcha: binary PcbDoc parse gives absolute coords; subtract board origin (1325,1305).

Related: [[roteamento-mcu]] [[altium-script-placement]] [[altium-eco-stale-compile]]
