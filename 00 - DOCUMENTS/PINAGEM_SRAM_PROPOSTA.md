# Pinagem proposta do harness SRAM na U201 (bancos 46 e 47) — revisão 2

Gerada em 2026-12-04 a partir da placa atual (etapa 1 modificada pelo usuário e novo stackup).

- Stackup atual: camadas de sinal Top, Int3, Int4 e Bottom (Int1/Int2/Int5/Int6 são planos). A etapa 1 (B601↔B600) fica como está, em Int3/Int4/Bottom.
- Cada net sai de uma via-in-pad na esfera da FPGA e chega à via-in-pad do SRAM **na mesma camada**: **0 vias novas** além das via-in-pad das esferas (antes: 44; proposta anterior: 15).
- Escalonamento: as esferas foram escolhidas para que, em cada camada, a ordem das saídas na FPGA siga a ordem das esferas no SRAM, sem cruzamentos.
- Distribuição: Top 23 nets, Int4 20, Int3 9, Bottom 9.
- B600 (D[15..0], CS1, UB1, LB1) → banco 47 (HP). B601 (D[31..16], CS2, UB2, LB2) → banco 46 (HD). Endereços/OE/WE divididos entre os dois. VCCO dos dois bancos = 1.8V_FPGA.
- GC/HDGC e VRP_47 ficaram livres. O banco 45 fica sem nenhum sinal do SRAM.
- Nets compartilhadas: a FPGA entra no SRAM indicado em "Entra em" (12 no B600, 11 no B601) e segue pela trilha da etapa 1.
- Verificação da prévia: 0 violações de folga (mínima 4,75 mil), curvas a 45°, nenhuma paralela Int3/Int4 empilhada (5 pares lado a lado a ~10,4 mil de distância horizontal).
- Comprimento etapa 2: 485–1016 mil. Maior total FPGA→SRAM mais distante: A9 com 1477 mil (inclui o laço da etapa 1 por baixo dos SRAMs em Int4).
- Prévia: `PINAGEM_SRAM_PROPOSTA.png` (Top, Int3 / Int4, Bottom; vista de cima).

| Net | Esfera atual | Banco atual | Esfera nova | Banco novo | Pino novo | Entra em | Camada | Vias novas | Compr. etapa 2 (mil) | Total FPGA→SRAM mais distante (mil) |
|---|---|---|---|---|---|---|---|---|---|---|
| A0 | Y17 | 45 | **G25** | 47 | IO_L7N_T1L_N1_QBC_47 | B600 A3 | Top | 0 | 485 | 890 |
| A1 | W17 | 45 | **W25** | 46 | IO_L26P_46 | B601 A4 | Int4 | 0 | 493 | 900 |
| A2 | AE21 | 45 | **J25** | 47 | IO_L8P_T1L_N2_47 | B600 A5 | Bottom | 0 | 533 | 940 |
| A3 | AE20 | 45 | **K25** | 47 | IO_L6N_T0U_N11_47 | B600 B3 | Int3 | 0 | 604 | 1010 |
| A4 | AB19 | 45 | **E24** | 47 | IO_L10P_T1U_N6_QBC_47 | B600 B4 | Top | 0 | 566 | 972 |
| A5 | AA19 | 45 | **V24** | 46 | IO_L27P_46 | B601 C3 | Top | 0 | 595 | 1001 |
| A6 | AD20 | 45 | **H24** | 47 | IO_L7P_T1L_N0_QBC_47 | B600 C4 | Int4 | 0 | 600 | 1006 |
| A7 | AC20 | 45 | **F21** | 47 | IO_T2U_N12_47 | B600 D4 | Top | 0 | 713 | 1117 |
| A8 | AD19 | 45 | **AD25** | 46 | IO_L25N_46 | B601 H2 | Int3 | 0 | 752 | 1177 |
| A9 | AC19 | 45 | **AA24** | 46 | IO_L32P_46 | B601 H3 | Bottom | 0 | 841 | 1477 |
| A10 | AB17 | 45 | **V25** | 46 | IO_L27N_46 | B601 H4 | Top | 0 | 705 | 1125 |
| A11 | AA17 | 45 | **E25** | 47 | IO_L10N_T1U_N7_QBC_47 | B600 H5 | Top | 0 | 699 | 1113 |
| A12 | AB20 | 45 | **Y25** | 46 | IO_L26N_46 | B601 G3 | Top | 0 | 668 | 1120 |
| A13 | AA20 | 45 | **AA25** | 46 | IO_L33P_46 | B601 G4 | Int4 | 0 | 692 | 1098 |
| A14 | Y19 | 45 | **H25** | 47 | IO_L8N_T1L_N3_47 | B600 F3 | Top | 0 | 644 | 1050 |
| A15 | W19 | 45 | **U25** | 46 | IO_L34N_46 | B601 F4 | Int4 | 0 | 657 | 1104 |
| A16 | V20 | 45 | **D25** | 47 | IO_L15P_T2L_N4_47 | B600 E4 | Bottom | 0 | 668 | 1073 |
| A17 | V19 | 45 | **AB25** | 46 | IO_L33N_46 | B601 D3 | Int4 | 0 | 611 | 1017 |
| A18 | AD22 | 45 | **U22** | 46 | IO_L31N_46 | B601 H1 | Bottom | 0 | 874 | 1280 |
| A19 | AC22 | 45 | **N23** | 46 | IO_L40P_46 | B600 G2 | Top | 0 | 805 | 1211 |
| A20 | AB22 | 45 | **C25** | 47 | IO_L15N_T2L_N5_47 | B600 H6 | Bottom | 0 | 709 | 1114 |
| D0 | AE24 | 46 | **C22** | 47 | IO_L19P_T3L_N0_DBC_47 | B600 B6 | Top | 0 | 627 | 627 |
| D1 | AD24 | 46 | **E22** | 47 | IO_L17P_T2U_N8_47 | B600 C5 | Bottom | 0 | 658 | 658 |
| D2 | AD25 | 46 | **C23** | 47 | IO_L16N_T2U_N7_QBC_47 | B600 C6 | Int4 | 0 | 625 | 625 |
| D3 | AC25 | 46 | **D23** | 47 | IO_L16P_T2U_N6_QBC_47 | B600 D5 | Int4 | 0 | 656 | 656 |
| D4 | Y25 | 46 | **A24** | 47 | IO_L22N_T3U_N7_DBC_47 | B600 E5 | Int3 | 0 | 706 | 706 |
| D5 | W25 | 46 | **B24** | 47 | IO_L20P_T3L_N2_47 | B600 F5 | Int4 | 0 | 732 | 732 |
| D6 | V25 | 46 | **A23** | 47 | IO_L22P_T3U_N6_DBC_47 | B600 F6 | Int3 | 0 | 751 | 751 |
| D7 | V24 | 46 | **B23** | 47 | IO_L19N_T3L_N1_DBC_47 | B600 G6 | Top | 0 | 755 | 755 |
| D8 | R22 | 46 | **K23** | 47 | IO_L3N_T0L_N5_47 | B600 B1 | Int4 | 0 | 601 | 601 |
| D9 | P22 | 46 | **L23** | 47 | IO_L3P_T0L_N4_47 | B600 C1 | Top | 0 | 631 | 631 |
| D10 | AB23 | 46 | **L25** | 47 | IO_L6P_T0U_N10_47 | B600 C2 | Top | 0 | 627 | 627 |
| D11 | AA23 | 46 | **A21** | 47 | IO_L23N_T3U_N9_47 | B600 D2 | Int4 | 0 | 1016 | 1016 |
| D12 | V23 | 46 | **M24** | 47 | IO_L2P_T0L_N2_47 | B600 E2 | Top | 0 | 701 | 701 |
| D13 | U23 | 46 | **J23** | 47 | IO_T1U_N12_47 | B600 F2 | Int4 | 0 | 719 | 719 |
| D14 | U22 | 46 | **L24** | 47 | IO_L2N_T0L_N3_47 | B600 F1 | Int4 | 0 | 701 | 701 |
| D15 | T22 | 46 | **M21** | 47 | IO_L1P_T0L_N0_DBC_47 | B600 G1 | Int4 | 0 | 838 | 838 |
| D16 | AB24 | 46 | **T22** | 46 | IO_L31P_46 | B601 B6 | Top | 0 | 622 | 622 |
| D17 | AA24 | 46 | **R22** | 46 | IO_L28N_46 | B601 C5 | Top | 0 | 692 | 692 |
| D18 | AB25 | 46 | **R25** | 46 | IO_L35P_46 | B601 C6 | Int4 | 0 | 567 | 567 |
| D19 | AA25 | 46 | **T23** | 46 | IO_L37N_46 | B601 D5 | Int4 | 0 | 661 | 661 |
| D20 | U25 | 46 | **P24** | 46 | IO_L38N_46 | B601 E5 | Top | 0 | 700 | 700 |
| D21 | U24 | 46 | **N25** | 46 | IO_L39P_46 | B601 F5 | Top | 0 | 711 | 711 |
| D22 | T25 | 46 | **P25** | 46 | IO_L39N_46 | B601 F6 | Int4 | 0 | 668 | 668 |
| D23 | R25 | 46 | **N24** | 46 | IO_L40N_46 | B601 G6 | Int4 | 0 | 742 | 742 |
| D24 | T20 | 46 | **AB24** | 46 | IO_L32N_46 | B601 B1 | Top | 0 | 563 | 563 |
| D25 | R20 | 46 | **AD24** | 46 | IO_L24P_46 | B601 C1 | Int4 | 0 | 606 | 606 |
| D26 | T23 | 46 | **AA23** | 46 | IO_L29P_46 | B601 C2 | Top | 0 | 625 | 625 |
| D27 | R23 | 46 | **AE24** | 46 | IO_L24N_46 | B601 D2 | Int4 | 0 | 678 | 678 |
| D28 | P24 | 46 | **AB23** | 46 | IO_L29N_46 | B601 E2 | Top | 0 | 713 | 713 |
| D29 | P23 | 46 | **V23** | 46 | IO_L30N_46 | B601 F2 | Bottom | 0 | 740 | 740 |
| D30 | P25 | 46 | **U23** | 46 | IO_L30P_46 | B601 F1 | Int3 | 0 | 770 | 770 |
| D31 | N25 | 46 | **AC25** | 46 | IO_L25P_46 | B601 G1 | Int3 | 0 | 680 | 680 |
| CS1 | AB21 | 45 | **B25** | 47 | IO_L20N_T3L_N3_47 | B600 B5 | Int3 | 0 | 556 | 556 |
| CS2 | Y22 | 45 | **U24** | 46 | IO_L34P_46 | B601 B5 | Top | 0 | 559 | 559 |
| LB1 | V18 | 45 | **J22** | 47 | IO_L9P_T1L_N4_47 | B600 A1 | Top | 0 | 591 | 591 |
| LB2 | Y20 | 45 | **R23** | 46 | IO_L37P_46 | B601 A1 | Int3 | 0 | 633 | 633 |
| OE | W22 | 45 | **T25** | 46 | IO_L35N_46 | B601 A2 | Bottom | 0 | 546 | 952 |
| UB1 | AA18 | 45 | **H22** | 47 | IO_L9N_T1L_N5_47 | B600 B2 | Int4 | 0 | 633 | 633 |
| UB2 | V17 | 45 | **P23** | 46 | IO_L38P_46 | B601 B2 | Bottom | 0 | 675 | 675 |
| WE | AB18 | 45 | **B22** | 47 | IO_L24N_T3U_N11_47 | B600 G5 | Int3 | 0 | 928 | 1334 |
