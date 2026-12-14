# Pinagem e roteamento — harness MCU (U201 ↔ U700)

Etapas 1 e 2 do `PROMPT_ROTEAMENTO_MCU.md`. A proposta foi aprovada em 2026-12-04 e **aplicada no Altium em 2026-12-05, ~00:50, sem salvar**. Este documento mostra o estado aplicado; veja a seção "Revisão na aplicação".

## Decisões do usuário

- **`MCU_WAIT`: remover.** A net não tem pad na U700; o FMC_NWAIT do STM32 é o PD6, na esfera B7. Na Etapa 2, sai do harness `MCU` (folhas 04 e 07) e da U201. A esfera AB8 (banco 65) fica livre e a via-in-pad dela é removida. Ficam **42 nets** para rotear.
- **`VCC_MCU` = 1,8 V**, confirmado. Vem do canal 4 do buck U200: R217 = 15k e R218 = 12k, com Vref de 0,8 V, dão 1,8 V. A ligação direta com os bancos 66/67 (1.8V_FPGA) está correta.

## Conferência do dump contra a tabela do prompt

- As 43 nets estão nas esferas da tabela, tanto na U201 quanto na U700. Há 85 via-in-pads MCU (42 + 42 + `MCU_WAIT`) e nenhuma trilha MCU.
- No corredor e sob a U700 só existem vias de outras nets e os componentes listados no prompt. Não há cobre de trilha em Top, Int3, Int4 ou Bottom na região.

## Resumo

| Item | Valor |
|---|---|
| Nets roteadas | 42 |
| Vias novas no meio das rotas | **0**: cada net numa só camada, de via-in-pad a via-in-pad |
| Via-in-pads novas na U201 | 42 (13,8/7,9 mil), uma em cada esfera nova |
| Via-in-pads removidas na U201 | 43: as 42 esferas antigas e a AB8 do `MCU_WAIT` |
| Camadas | Top 12, Int3 13, Int4 6, Bottom 11 |
| Bancos novos | 66: 21, 67: 21. Nenhum GC/HDGC/VRP; banco 65 sem nets MCU |
| Comprimento total | 29.1 pol |
| Endereços (A0–A20) | 541 – 934 mil, diferença 393 mil (limite 500) |
| Dados (D0–D15) | 591 – 730 mil, diferença 139 mil |
| Controle (CS/OE/WE/UB/LB) | 667 – 819 mil, diferença 152 mil |
| Maior trecho | MCU_A2, 934 mil (< 1 pol) |

## Revisão na aplicação (2026-12-05)

A checagem final, rodada direto na placa ao vivo depois de aplicar a proposta, achou um problema que a checagem da Etapa 1 não cobria. Cinco via-in-pads novas caíam em cima dos pads 0603 de desacoplamento no Bottom, sob a U201:
- MCU_D2 em H2 (C274, GND);
- MCU_A14 em N2 (C277, GND);
- MCU_A17 em P2 (C277, GND);
- MCU_A11 em W1 (C267, 1.8V_FPGA);
- MCU_A12 em M2 (C277, 1.8V_FPGA).

Três delas fariam curto. Foi corrigido na mesma sessão, antes do DRC:
- as esferas H2, N2, M2, P2, W1, H5, E2 e W3 saíram da lista de candidatas, porque a via colidiria com um pad;
- as 5 nets foram re-roteadas, com as outras 37 fixas. A MCU_A1 também mudou, de M1 para L4, para abrir caminho;
- a troca foi aplicada no PCB e na folha 04, e o dump foi conferido de novo.

| Net | Proposta (Etapa 1) | Aplicado |
|---|---|---|
| MCU_A1 | M1, Int3 | L4, Int3 |
| MCU_A11 | W1, Int4 | AB2, Bottom |
| MCU_A12 | M2, Int4 | K4, Int4 |
| MCU_A14 | N2, Top | M1, Top |
| MCU_A17 | P2, Int3 | R4, Int3 |
| MCU_D2 | H2, Int3 | G3, Int3 |

A checagem de folga desta versão inclui via × pad SMD.

## Tabela de pinagem

Comprimento medido de centro a centro das esferas. A folga é a menor distância cobre-cobre da trilha a qualquer outro objeto (regra: 4 mil).

| Net | Esfera antiga | Banco | Pino antigo | **Esfera nova** | **Banco** | Pino novo (`xcsu35psbvb625pkg.csv`) | U700 | Camada | Vias novas | Compr. (mil) | Folga mín. (mil) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| MCU_A0 | AB9 | 65 | IO_L1N_65 | **E1** | **67** | IO_L3P_67 | E3 | Bottom | 0 | 827 | 6.86 |
| MCU_A1 | AA9 | 65 | IO_L1P_65 | **L4** | **67** | IO_L2N_67 | E2 | Int3 | 0 | 888 | 6.86 |
| MCU_A2 | AE9 | 65 | IO_L2N_65 | **C1** | **67** | IO_L4P_67 | E1 | Int3 | 0 | 935 | 6.86 |
| MCU_A3 | AE10 | 65 | IO_L2P_65 | **L3** | **67** | IO_L16N_AD14N_67 | E5 | Top | 0 | 762 | 4.89 |
| MCU_A4 | AD6 | 65 | IO_L3N_65 | **L1** | **67** | IO_L1P_67 | F3 | Bottom | 0 | 762 | 6.86 |
| MCU_A5 | AD7 | 65 | IO_L3P_65 | **F1** | **67** | IO_L10N_AD12N_67 | F4 | Int4 | 0 | 796 | 6.86 |
| MCU_A6 | AE5 | 65 | IO_L4N_65 | **AA2** | **66** | IO_L31N_D05_OSPID01_66 | G5 | Bottom | 0 | 883 | 6.86 |
| MCU_A7 | AE6 | 65 | IO_L4P_65 | **V2** | **66** | IO_L26N_66 | J6 | Top | 0 | 712 | 4.89 |
| MCU_A8 | AE7 | 65 | IO_L5N_65 | **Y1** | **66** | IO_L27P_66 | M7 | Int4 | 0 | 636 | 13.38 |
| MCU_A9 | AE8 | 65 | IO_L5P_65 | **R3** | **66** | IO_L35P_PERSTN0_B_66 | H6 | Top | 0 | 731 | 4.89 |
| MCU_A10 | Y9 | 65 | IO_L8N_D30_65 | **AC1** | **66** | IO_L30P_D10_OSPID06_66 | L7 | Top | 0 | 688 | 6.54 |
| MCU_A11 | W9 | 65 | IO_L8P_D31_65 | **AB2** | **66** | IO_L32P_BUSY_66 | M8 | Bottom | 0 | 662 | 6.86 |
| MCU_A12 | AC7 | 65 | IO_L9N_D26_65 | **K4** | **67** | IO_L13P_AD9P_67 | F12 | Int4 | 0 | 599 | 4.24 |
| MCU_A13 | AB7 | 65 | IO_L9P_D28_65 | **P1** | **66** | IO_L42P_66 | F7 | Bottom | 0 | 636 | 6.86 |
| MCU_A14 | Y6 | 65 | IO_L10N_D22_65 | **M1** | **67** | IO_L15N_67 | F10 | Top | 0 | 542 | 6.75 |
| MCU_A15 | W6 | 65 | IO_L10P_D24_65 | **M4** | **67** | IO_L2P_67 | F8 | Top | 0 | 699 | 4.89 |
| MCU_A16 | AC6 | 65 | IO_L11N_D20_65 | **P4** | **66** | IO_L40N_66 | G11 | Int3 | 0 | 605 | 6.86 |
| MCU_A17 | AB6 | 65 | IO_L11P_65 | **R4** | **66** | IO_L33P_FCS1_B_66 | G9 | Int3 | 0 | 668 | 6.86 |
| MCU_A18 | AB4 | 65 | IO_L12N_D16_65 | **T3** | **66** | IO_L35N_SMBALERT_66 | G10 | Int4 | 0 | 618 | 6.86 |
| MCU_A19 | AB5 | 65 | IO_L12P_D18_65 | **G1** | **67** | IO_L10P_AD12P_67 | B3 | Top | 0 | 762 | 6.75 |
| MCU_A20 | AD4 | 65 | IO_L13N_65 | **J1** | **67** | IO_L17P_67 | D3 | Top | 0 | 762 | 6.54 |
| MCU_CS | AC4 | 65 | IO_L13P_D14_65 | **K3** | **67** | IO_L11P_67 | E7 | Bottom | 0 | 699 | 6.55 |
| MCU_D0 | U5 | 66 | IO_L24N_66 | **K1** | **67** | IO_L1N_67 | G8 | Int4 | 0 | 631 | 6.86 |
| MCU_D1 | U6 | 66 | IO_L24P_66 | **M3** | **67** | IO_L16P_AD14P_67 | G7 | Int3 | 0 | 699 | 6.86 |
| MCU_D2 | AB3 | 66 | IO_L25N_66 | **G3** | **67** | IO_L20N_AD10N_67 | C8 | Int3 | 0 | 681 | 6.86 |
| MCU_D3 | AA3 | 66 | IO_L25P_66 | **H1** | **67** | IO_L17N_67 | B8 | Int3 | 0 | 592 | 6.86 |
| MCU_D4 | V2 | 66 | IO_L26N_66 | **N3** | **67** | IO_L8P_AD15P_67 | G6 | Top | 0 | 731 | 4.89 |
| MCU_D5 | U2 | 66 | IO_L26P_66 | **U1** | **66** | IO_L39N_66 | K7 | Int3 | 0 | 623 | 6.86 |
| MCU_D6 | AA1 | 66 | IO_L27N_66 | **T1** | **66** | IO_L39P_D04_OSPID00_66 | J7 | Int3 | 0 | 623 | 6.86 |
| MCU_D7 | Y1 | 66 | IO_L27P_66 | **AA1** | **66** | IO_L27N_66 | L8 | Int3 | 0 | 631 | 6.86 |
| MCU_D8 | P6 | 66 | IO_L28N_66 | **R1** | **66** | IO_L42N_66 | H7 | Int3 | 0 | 623 | 6.86 |
| MCU_D9 | N6 | 66 | IO_L28P_66 | **AB1** | **66** | IO_L32N_66 | M9 | Int3 | 0 | 599 | 11.75 |
| MCU_D10 | V5 | 66 | IO_L29N_D11_OSPID07_66 | **U2** | **66** | IO_L26P_66 | J8 | Bottom | 0 | 636 | 6.86 |
| MCU_D11 | V6 | 66 | IO_L29P_66 | **AD1** | **66** | IO_L30N_D08_OSPID04_66 | M10 | Top | 0 | 594 | 11.75 |
| MCU_D12 | AD1 | 66 | IO_L30N_D08_OSPID04_66 | **U3** | **66** | IO_L37N_D09_OSPID05_66 | K8 | Bottom | 0 | 668 | 6.86 |
| MCU_D13 | AC1 | 66 | IO_L30P_D10_OSPID06_66 | **P3** | **66** | IO_L41P_OSPI_RST_B_66 | H10 | Bottom | 0 | 592 | 6.86 |
| MCU_D14 | AA2 | 66 | IO_L31N_D05_OSPID01_66 | **T4** | **66** | IO_L33N_CSI_B_66 | H9 | Bottom | 0 | 668 | 6.86 |
| MCU_D15 | Y3 | 66 | IO_L31P_D07_OSPID03_66 | **V1** | **66** | IO_L34P_I2C_SDA_66 | H8 | Int4 | 0 | 631 | 13.38 |
| MCU_LB | V9 | 65 | IO_L15P_65 | **D1** | **67** | IO_L3N_67 | A2 | Top | 0 | 820 | 13.27 |
| MCU_OE | AE3 | 65 | IO_L14N_65 | **J2** | **67** | IO_L18P_67 | C7 | Top | 0 | 668 | 4.89 |
| MCU_UB | V8 | 65 | IO_L15N_65 | **J3** | **67** | IO_L11N_67 | C4 | Int3 | 0 | 794 | 6.86 |
| MCU_WE | AE4 | 65 | IO_L14P_65 | **H3** | **67** | IO_L20P_AD10P_67 | D7 | Bottom | 0 | 712 | 5.91 |
| MCU_WAIT | AB8 | 65 | IO_L16N_D27_65 | — | — | removida (decisão do usuário) | — | — | — | — | — |

## Checagem de folga e geometria

Checagem independente do roteador. Usa as trilhas finais (largura 4 mil) contra a placa ao vivo. A base já considera as 43 via-in-pads antigas removidas e as 42 novas colocadas.

- **Folga trilha × pads, vias, trilhas existentes e componentes**, em Top, Int3, Int4 e Bottom: **0 violações**. Menor folga: 4.24 mil (MCU_A12 × via GND).
- **Folga entre trilhas novas** na mesma camada: 0 violações; já entra no número acima.
- **Vias novas × vias e pads existentes** (inclusive os pads SMD do Bottom sob a U201): 0 violações. Todas respeitam cobre ≥ 4 mil e furo-a-furo ≥ 10 mil.
- **Ângulos**: todos os segmentos estão em múltiplos de 45° e todas as curvas são de 45°. Não há curvas de 90°, ângulos agudos nem stubs.
- **Int3 × Int4**: nenhum par de trilhas paralelas sobrepostas a menos de 10 mil. Os únicos toques são em ponto, quando uma trilha cruza a outra numa curva.
- **Cruzamentos na mesma camada**: nenhum. A ordem das saídas na U201 segue a ordem das esferas na U700 em cada camada.
- **Comprimentos**: diferença ≤ 500 mil em todos os grupos (endereços 393, dados 139, controle 152). Não há serpentinas.

## Observações

- **Pinos de dupla função** no banco 66: OSPI D04–D11, I2C_SDA, PERSTN0_B, SMBALERT, CSI_B, FCS1_B, BUSY, OSPI_RST_B, OSPI_ECC_FAIL. São I/O comuns depois da configuração. A configuração desta placa é QSPI x4 pelo banco 0 (CFG_D0–D3, CCLK, FCS_B), então eles não entram em conflito. A pinagem atual já usava pinos D/OSPI nos bancos 65 e 66.
- **Esferas novas mais internas da U201**: são M4 (A15), T4 (D14), L4 (A1), K4 (A12) e R4 (A17), na linha 4. O escape delas passa pelos canais entre as esferas das linhas 1–3, na mesma camada. As esferas livres da U201 sem net só têm pad no Top; nas camadas internas o canal fica livre.
- **Top**: o corredor passa entre C711, C715–C717 e TP701 com folga ≥ 4,9 mil. Nenhuma trilha passa sob C718–C720 nem sob C705–C710.
- **Bottom**: as saídas evitam o desacoplamento C264–C288 sob a U201.
- Etapa 2 (feita): backups, folha 04 (labels e fios para as esferas novas) e remoção do `MCU_WAIT` nas folhas 04 e 07. No PCB, por script: nets dos pads, vias, trilhas e uma net de teste primeiro. Depois, DRC pelo usuário e `pinagem_fpga_io.txt`.

![Prévia por camada](PINAGEM_MCU_PROPOSTA.png)

Prévia: um painel por camada (Top, Int3, Int4, Bottom), com a U700 em cima e a U201 embaixo. Azul = endereços, verde = dados, laranja = controle. Bolinhas coloridas = via-in-pads novas na U201; roxo = via-in-pads da U700.
