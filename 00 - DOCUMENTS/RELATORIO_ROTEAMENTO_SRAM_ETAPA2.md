# Roteamento SRAM — etapa 2 (FPGA → SRAMs)
Aplicado em 2026-12-02 na instância aberta do Altium (sem salvar). Comprimentos em mil.

## Endereços/controle (FPGA → B601 → B600)

| Net | Bola FPGA | Destino | Camadas (etapa 2) | Vias novas | Etapa 2 | Etapa 1 | Total |
|---|---|---|---|---|---|---|---|
| A0 | Y17 | B601.A3, B600.A3 | Int1, Int3 | 1 | 805 | 406 | 1211 |
| A1 | W17 | B601.A4, B600.A4 | Int3, Int6 | 1 | 800 | 406 | 1206 |
| A2 | AE21 | B601.A5, B600.A5 | Int3 | 0 | 780 | 406 | 1185 |
| A3 | AE20 | B601.B3, B600.B3 | Int3, Int4 | 1 | 753 | 406 | 1159 |
| A4 | AB19 | B601.B4, B600.B4 | Int3, Int6 | 2 | 758 | 406 | 1164 |
| A5 | AA19 | B601.C3, B600.C3 | Int1, Int3 | 1 | 999 | 406 | 1405 |
| A6 | AD20 | B601.C4, B600.C4 | Int3, Int4 | 1 | 834 | 406 | 1240 |
| A7 | AC20 | B601.D4, B600.D4 | Int4, Int6 | 2 | 862 | 406 | 1268 |
| A8 | AD19 | B601.H2, B600.H2 | Int6 | 0 | 954 | 406 | 1360 |
| A9 | AC19 | B601.H3, B600.H3 | Int3 | 0 | 1115 | 406 | 1521 ⚠ |
| A10 | AB17 | B601.H4, B600.H4 | Int6 | 0 | 1213 | 406 | 1619 ⚠ |
| A11 | AA17 | B601.H5, B600.H5 | Int6 | 0 | 1330 | 406 | 1736 ⚠ |
| A12 | AB20 | B601.G3, B600.G3 | Int3 | 0 | 1073 | 406 | 1479 |
| A13 | AA20 | B601.G4, B600.G4 | Int1, Int6 | 2 | 933 | 406 | 1339 |
| A14 | Y19 | B601.F3, B600.F3 | Int3, Int6 | 2 | 1206 | 406 | 1612 ⚠ |
| A15 | W19 | B601.F4, B600.F4 | Int3, Int6 | 1 | 1152 | 406 | 1557 ⚠ |
| A16 | V20 | B601.E4, B600.E4 | Int1, Int3, Int4 | 2 | 1103 | 406 | 1509 ⚠ |
| A17 | V19 | B601.D3, B600.D3 | Int1 | 0 | 988 | 406 | 1394 |
| A18 | AD22 | B601.H1, B600.H1 | Int1, Int6 | 1 | 851 | 406 | 1256 |
| A19 | AC22 | B601.G2, B600.G2 | Int1 | 0 | 817 | 406 | 1223 |
| A20 | AB22 | B601.H6, B600.H6 | Int1, Int4 | 1 | 1056 | 465 | 1521 ⚠ |
| OE | W22 | B601.A2, B600.A2 | Int6 | 0 | 612 | 406 | 1018 |
| WE | AB18 | B601.G5, B600.G5 | Int1 | 0 | 1182 | 406 | 1588 ⚠ |

Mín 1018 · máx 1736 · diferença 718 mil.

## D[15..0] + CS1/UB1/LB1 (FPGA → B600)

| Net | Bola FPGA | Destino | Camadas (etapa 2) | Vias novas | Etapa 2 | Etapa 1 | Total |
|---|---|---|---|---|---|---|---|
| D0 | AE24 | B600.B6 | Int3, Int6 | 1 | 998 | 0 | 998 |
| D1 | AD24 | B600.C5 | Int1, Int3 | 1 | 884 | 0 | 884 |
| D2 | AD25 | B600.C6 | Int3, Int6 | 1 | 900 | 0 | 900 |
| D3 | AC25 | B600.D5 | Int1, Int3 | 1 | 865 | 0 | 865 |
| D4 | Y25 | B600.E5 | Int3 | 0 | 820 | 0 | 820 |
| D5 | W25 | B600.F5 | Int3 | 0 | 850 | 0 | 850 |
| D6 | V25 | B600.F6 | Int3 | 0 | 836 | 0 | 836 |
| D7 | V24 | B600.G6 | Int3 | 0 | 923 | 0 | 923 |
| D8 | R22 | B600.B1 | Int4, Int6 | 1 | 704 | 0 | 704 |
| D9 | P22 | B600.C1 | Int4 | 0 | 718 | 0 | 718 |
| D10 | AB23 | B600.C2 | Int3 | 0 | 860 | 0 | 860 |
| D11 | AA23 | B600.D2 | Int3, Int4 | 1 | 837 | 0 | 837 |
| D12 | V23 | B600.E2 | Int3, Int4 | 1 | 844 | 0 | 844 |
| D13 | U23 | B600.F2 | Int3, Int4 | 1 | 878 | 0 | 878 |
| D14 | U22 | B600.F1 | Int1, Int4 | 1 | 896 | 0 | 896 |
| D15 | T22 | B600.G1 | Int4 | 0 | 874 | 0 | 874 |
| CS1 | AB21 | B600.B5 | Int1, Int3, Int6 | 2 | 914 | 0 | 914 |
| UB1 | AA18 | B600.B2 | Int4 | 0 | 989 | 0 | 989 |
| LB1 | V18 | B600.A1 | Int1 | 0 | 908 | 0 | 908 |

Mín 704 · máx 998 · diferença 295 mil.

## D[31..16] + CS2/UB2/LB2 (FPGA → B601)

| Net | Bola FPGA | Destino | Camadas (etapa 2) | Vias novas | Etapa 2 | Etapa 1 | Total |
|---|---|---|---|---|---|---|---|
| D16 | AB24 | B601.B6 | Int4 | 0 | 625 | 0 | 625 |
| D17 | AA24 | B601.C5 | Int1, Int4, Top | 2 | 1102 | 0 | 1102 |
| D18 | AB25 | B601.C6 | Int4 | 0 | 630 | 0 | 630 |
| D19 | AA25 | B601.D5 | Int1, Int4 | 1 | 631 | 0 | 631 |
| D20 | U25 | B601.E5 | Int3, Int4 | 1 | 682 | 0 | 682 |
| D21 | U24 | B601.F5 | Int4 | 0 | 727 | 0 | 727 |
| D22 | T25 | B601.F6 | Int1, Int4 | 2 | 669 | 0 | 669 |
| D23 | R25 | B601.G6 | Int4 | 0 | 698 | 0 | 698 |
| D24 | T20 | B601.B1 | Int6 | 0 | 758 | 0 | 758 |
| D25 | R20 | B601.C1 | Int1, Int4 | 1 | 821 | 0 | 821 |
| D26 | T23 | B601.C2 | Int1, Int6 | 1 | 805 | 0 | 805 |
| D27 | R23 | B601.D2 | Int1, Top | 1 | 746 | 0 | 746 |
| D28 | P24 | B601.E2 | Int1, Int6 | 1 | 786 | 0 | 786 |
| D29 | P23 | B601.F2 | Int1, Int4 | 1 | 792 | 0 | 792 |
| D30 | P25 | B601.F1 | Int1, Int4 | 1 | 746 | 0 | 746 |
| D31 | N25 | B601.G1 | Int6, Top | 1 | 819 | 0 | 819 |
| CS2 | Y22 | B601.B5 | Int1, Int4 | 1 | 676 | 0 | 676 |
| UB2 | V17 | B601.B2 | Int3, Int4 | 1 | 1122 | 0 | 1122 |
| LB2 | Y20 | B601.A1 | Int6 | 0 | 661 | 0 | 661 |

Mín 625 · máx 1122 · diferença 498 mil.
