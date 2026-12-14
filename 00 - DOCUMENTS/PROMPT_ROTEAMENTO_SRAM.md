# Prompt — Roteamento FPGA ↔ SRAM (harness "SRAM")

> Cole o texto abaixo (a partir de "Tarefa") numa sessão nova do Claude Code aberta em `C:\repositorio_remoto\FPGAging_Lite`.
> Dados extraídos do dump do Altium aberto em 2026-12-02 10:24 (coordenadas em mil, origem da placa).

---

## Tarefa

Rotear no `02 - PCB\PCB1.PcbDoc` (aberto no Altium AD24) **todas as 61 nets do harness `SRAM`** (folhas `05 - FPGA_IO_SRAM` e `06 - SRAM_FLASH`) entre a FPGA **U201** (XCSU35P, BGA625, passo 0,8 mm) e as duas SRAMs **B601** e **B600** (IS61WV204816ALL, BGA48, passo 0,75 mm). O harness `FLASH` **não** entra nesta tarefa. Não mexer em nenhuma outra net, plano, componente ou regra.

O roteamento tem **duas etapas, nesta ordem**. Entre elas, parar e esperar a revisão do usuário:

### Etapa 1 — Barramento compartilhado entre as SRAMs (B601 ↔ B600)
Primeiro, ligar **somente** as 23 nets que as duas SRAMs compartilham: `SRAM_A[20..0]`, `SRAM_OE` e `SRAM_WE`.
- B601 e B600 têm o mesmo footprint, a mesma rotação (0°) e a mesma altura. A B600 fica deslocada **+393,7 mil em X**. Cada net compartilhada liga a **mesma bola** nas duas peças (ex.: `SRAM_A9` = H3 nas duas).
- Todas as bolas já têm via-in-pad passante (13,8/7,9 mil). Assim, cada net está disponível em todas as camadas nas duas pontas. Preferir ligar cada net **numa única camada, de via a via, sem vias novas**.
- Bolas da mesma linha não podem seguir todas retas na mesma camada. A linha H, por exemplo, tem A18, A8, A9, A10, A11 e A20. Distribuir essas nets entre camadas e/ou desviar pelos canais entre linhas: cabe 1 trilha de 4 mil por canal de 0,75 mm.
- O vão entre as SRAMs (x 630 → 876) tem **C603/C605 no Top e C602/C604 no Bottom** (x 705 e 804, y 370). Atravessar esse vão pelas camadas internas.
- Ao final da etapa 1, deixar o mais livre possível o lado da B601 voltado para a FPGA (linha A em y 473 e lado esquerdo), porque a etapa 2 chega por ali.
- **Parar**: gerar uma prévia por camada e um relatório, e esperar a aprovação.

### Etapa 2 — Da FPGA até as SRAMs
Depois da aprovação da etapa 1, ligar a U201 às SRAMs:
- **Nets compartilhadas** (as 23 da etapa 1): da bola da FPGA até a **B601**, em cadeia FPGA → B601 → B600 (a B601 é a mais próxima da FPGA). Conectar na via-in-pad da bola da B601 ou num ponto do barramento a ≤ 100 mil dela.
- **Nets ponto a ponto** (38):
  - `SRAM_D[15..0]`, `SRAM_CS1`, `SRAM_UB1` e `SRAM_LB1` → B600;
  - `SRAM_D[31..16]`, `SRAM_CS2`, `SRAM_UB2` e `SRAM_LB2` → B601.
- Atenção ao cruzamento do pinout: os dados da **B600** (à direita) saem de bolas à esquerda no BGA (D0–D3 nas colunas AE/AD/AC). Os dados da **B601** (à esquerda) saem de colunas à direita (D24–D31 nas colunas T/R/P/N). Os grupos se cruzam no corredor, então resolver com a atribuição de camadas, não com desvios longos.
- **Parar de novo** para a revisão.

## Contexto físico

**Posições** (centro, mil):
- U201 em (750,7; 1334,5), Top, rot 270. As bolas vão de x 373 a 1129 e de y 957 a 1712.
- B601 em (555,9; 370,0) e B600 em (949,6; 370,0), ambas no Top, rot 0. A linha A fica em y 473 (lado da FPGA) e a linha H em y 267.
- O corredor livre entre a borda inferior do BGA (y 957) e a linha A das SRAMs (y 473) tem ~480 mil.

**Bolas SRAM na FPGA**: todas ficam no canto inferior esquerdo do BGA.
- Colunas N…AE (x 751 → 373); AE é a coluna externa esquerda.
- Linhas 17…25 (y 1209 → 957); a linha 25 é a externa de baixo.
- A profundidade chega a 9 linhas. As linhas externas (25, 24) e as colunas AE/AD saem pelo Top; as internas saem pelas camadas internas.
- Há bolas de GND/VCCO intercaladas, também com via-in-pad. Elas são obstáculos em todas as camadas.

**Stackup (8 camadas)**:
| # | Camada | Uso | Referência |
|---|---|---|---|
| 1 | Top | sinal (microstrip); só o escape das linhas externas | Int1 (2,8 mil); evitar trechos longos |
| 2 | Int1 (Sign) | sinal | Int2 GND (9 mil) |
| 3 | Int2 (GND) | plano: **não rotear** | — |
| 4 | Int3 (Sign) | sinal | Int2 GND (2,8 mil) |
| 5 | Int4 (Sign) | sinal | Int5 PWR (2,8 mil) |
| 6 | Int5 (PWR) | plano: **não rotear** | — |
| 7 | Int6 (Sign) | sinal | Int5 PWR (9 mil) |
| 8 | Bottom | **evitar**: há capacitores de desacoplamento sob o BGA (C284 (672, 988), C290 (1050, 988), VCCO) e C602/C604 entre as SRAMs | — |

Int3 e Int4 são adjacentes (9 mil entre elas): rotear essas duas em **direções ortogonais**, ou não sobrepor trilhas paralelas.

**Regras ativas**: Clearance 4 mil; Width 4–20 mil (preferida 10); vias com mínimo de 13,8/7,9 (padrão 17,7/11,8); Hole-to-hole 10 mil; topologia Shortest.
- Trilha de **4 mil** dentro dos BGAs. Cabe 1 trilha por canal entre vias: sobram 17,7 mil livres no passo de 0,8 mm e 15,7 no de 0,75 mm.
- Fora dos BGAs, trilhas de 4–5 mil, com espaçamento ≥ 8 mil entre nets paralelas onde der.
- Cantos a 45°, sem ângulos agudos e sem stubs soltos.

**Obstáculos conhecidos no corredor**:
- Borda esquerda: U203 (176, 970), U204 (176, 699) e R220/R223/C271 (x 223).
- R226/C273 (x 1180, y 485–535).
- C602–C605 entre as SRAMs.
- 4 vias GND e 4 vias 1.8V no corredor (ler as posições no dump).

**Requisitos elétricos**: SRAM assíncrona de 10 ns, 3,3 V (banco VCCO68 3,3 V). Os trechos são curtos (< 1,5 pol), então não há casamento rígido de comprimento: **sem serpentinas**. Reportar o comprimento de cada net e sinalizar qualquer uma > 1500 mil, ou com diferença > 500 mil dentro de um grupo (D[15..0], D[31..16], endereços).

**Atenção aos nomes**: o arquivo `.Harness` usa `SRAM_CE1/CE2`, mas as nets no PCB se chamam **`SRAM_CS1/CS2`**. Usar os nomes do PCB e avisar o usuário da divergência, sem corrigir o esquemático.

## Tabela de nets (61)

Na etapa 1 entram só as linhas com topologia FPGA→B601→B600 (trecho B601↔B600). Na etapa 2 entram todas (trecho FPGA→SRAM).

| Net | U201 (FPGA) | B601 | B600 | Topologia |
|---|---|---|---|---|
| SRAM_A0 | Y17 (530, 1209) | A3 (541, 473) | A3 (935, 473) | FPGA→B601→B600 |
| SRAM_A1 | W17 (562, 1209) | A4 (571, 473) | A4 (964, 473) | FPGA→B601→B600 |
| SRAM_A2 | AE21 (373, 1083) | A5 (600, 473) | A5 (994, 473) | FPGA→B601→B600 |
| SRAM_A3 | AE20 (373, 1114) | B3 (541, 444) | B3 (935, 444) | FPGA→B601→B600 |
| SRAM_A4 | AB19 (467, 1146) | B4 (571, 444) | B4 (964, 444) | FPGA→B601→B600 |
| SRAM_A5 | AA19 (499, 1146) | C3 (541, 414) | C3 (935, 414) | FPGA→B601→B600 |
| SRAM_A6 | AD20 (404, 1114) | C4 (571, 414) | C4 (964, 414) | FPGA→B601→B600 |
| SRAM_A7 | AC20 (436, 1114) | D4 (571, 385) | D4 (964, 385) | FPGA→B601→B600 |
| SRAM_A8 | AD19 (404, 1146) | H2 (512, 267) | H2 (905, 267) | FPGA→B601→B600 |
| SRAM_A9 | AC19 (436, 1146) | H3 (541, 267) | H3 (935, 267) | FPGA→B601→B600 |
| SRAM_A10 | AB17 (467, 1209) | H4 (571, 267) | H4 (964, 267) | FPGA→B601→B600 |
| SRAM_A11 | AA17 (499, 1209) | H5 (600, 267) | H5 (994, 267) | FPGA→B601→B600 |
| SRAM_A12 | AB20 (467, 1114) | G3 (541, 296) | G3 (935, 296) | FPGA→B601→B600 |
| SRAM_A13 | AA20 (499, 1114) | G4 (571, 296) | G4 (964, 296) | FPGA→B601→B600 |
| SRAM_A14 | Y19 (530, 1146) | F3 (541, 326) | F3 (935, 326) | FPGA→B601→B600 |
| SRAM_A15 | W19 (562, 1146) | F4 (571, 326) | F4 (964, 326) | FPGA→B601→B600 |
| SRAM_A16 | V20 (593, 1114) | E4 (571, 355) | E4 (964, 355) | FPGA→B601→B600 |
| SRAM_A17 | V19 (593, 1146) | D3 (541, 385) | D3 (935, 385) | FPGA→B601→B600 |
| SRAM_A18 | AD22 (404, 1051) | H1 (482, 267) | H1 (876, 267) | FPGA→B601→B600 |
| SRAM_A19 | AC22 (436, 1051) | G2 (512, 296) | G2 (905, 296) | FPGA→B601→B600 |
| SRAM_A20 | AB22 (467, 1051) | H6 (630, 267) | H6 (1023, 267) | FPGA→B601→B600 |
| SRAM_OE | W22 (562, 1051) | A2 (512, 473) | A2 (905, 473) | FPGA→B601→B600 |
| SRAM_WE | AB18 (467, 1177) | G5 (600, 296) | G5 (994, 296) | FPGA→B601→B600 |
| SRAM_D0 | AE24 (373, 988) | — | B6 (1023, 444) | ponto a ponto |
| SRAM_D1 | AD24 (404, 988) | — | C5 (994, 414) | ponto a ponto |
| SRAM_D2 | AD25 (404, 957) | — | C6 (1023, 414) | ponto a ponto |
| SRAM_D3 | AC25 (436, 957) | — | D5 (994, 385) | ponto a ponto |
| SRAM_D4 | Y25 (530, 957) | — | E5 (994, 355) | ponto a ponto |
| SRAM_D5 | W25 (562, 957) | — | F5 (994, 326) | ponto a ponto |
| SRAM_D6 | V25 (593, 957) | — | F6 (1023, 326) | ponto a ponto |
| SRAM_D7 | V24 (593, 988) | — | G6 (1023, 296) | ponto a ponto |
| SRAM_D8 | R22 (688, 1051) | — | B1 (876, 444) | ponto a ponto |
| SRAM_D9 | P22 (719, 1051) | — | C1 (876, 414) | ponto a ponto |
| SRAM_D10 | AB23 (467, 1020) | — | C2 (905, 414) | ponto a ponto |
| SRAM_D11 | AA23 (499, 1020) | — | D2 (905, 385) | ponto a ponto |
| SRAM_D12 | V23 (593, 1020) | — | E2 (905, 355) | ponto a ponto |
| SRAM_D13 | U23 (625, 1020) | — | F2 (905, 326) | ponto a ponto |
| SRAM_D14 | U22 (625, 1051) | — | F1 (876, 326) | ponto a ponto |
| SRAM_D15 | T22 (656, 1051) | — | G1 (876, 296) | ponto a ponto |
| SRAM_CS1 | AB21 (467, 1083) | — | B5 (994, 444) | ponto a ponto |
| SRAM_UB1 | AA18 (499, 1177) | — | B2 (905, 444) | ponto a ponto |
| SRAM_LB1 | V18 (593, 1177) | — | A1 (876, 473) | ponto a ponto |
| SRAM_D16 | AB24 (467, 988) | B6 (630, 444) | — | ponto a ponto |
| SRAM_D17 | AA24 (499, 988) | C5 (600, 414) | — | ponto a ponto |
| SRAM_D18 | AB25 (467, 957) | C6 (630, 414) | — | ponto a ponto |
| SRAM_D19 | AA25 (499, 957) | D5 (600, 385) | — | ponto a ponto |
| SRAM_D20 | U25 (625, 957) | E5 (600, 355) | — | ponto a ponto |
| SRAM_D21 | U24 (625, 988) | F5 (600, 326) | — | ponto a ponto |
| SRAM_D22 | T25 (656, 957) | F6 (630, 326) | — | ponto a ponto |
| SRAM_D23 | R25 (688, 957) | G6 (630, 296) | — | ponto a ponto |
| SRAM_D24 | T20 (656, 1114) | B1 (482, 444) | — | ponto a ponto |
| SRAM_D25 | R20 (688, 1114) | C1 (482, 414) | — | ponto a ponto |
| SRAM_D26 | T23 (656, 1020) | C2 (512, 414) | — | ponto a ponto |
| SRAM_D27 | R23 (688, 1020) | D2 (512, 385) | — | ponto a ponto |
| SRAM_D28 | P24 (719, 988) | E2 (512, 355) | — | ponto a ponto |
| SRAM_D29 | P23 (719, 1020) | F2 (512, 326) | — | ponto a ponto |
| SRAM_D30 | P25 (719, 957) | F1 (482, 326) | — | ponto a ponto |
| SRAM_D31 | N25 (751, 957) | G1 (482, 296) | — | ponto a ponto |
| SRAM_CS2 | Y22 (530, 1051) | B5 (600, 444) | — | ponto a ponto |
| SRAM_UB2 | V17 (593, 1209) | B2 (512, 444) | — | ponto a ponto |
| SRAM_LB2 | Y20 (530, 1114) | A1 (482, 473) | — | ponto a ponto |

## Como executar (método já validado neste projeto)

1. **Estado real**: o usuário trabalha no Altium sem salvar. Ler a placa com o `dump.pas` (BoardIterator → COMP/PAD/TRK/ARC/VIA/TXT + BoardOutline) rodado na instância aberta, e não o arquivo em disco. Comparar o resultado com esta tabela; se algo divergir, parar e perguntar.
2. **Backup** antes de cada etapa: `02 - PCB\PCB1.PcbDoc.bak-antes-roteamento-sram-etapa1` (e `-etapa2`).
3. **Planejar em Python** (`C:\Users\Vitorino\AppData\Local\Python\pythoncore-3.14-64\python.exe`):
   - definir a camada de cada net e o caminho de cada trilha;
   - checar o clearance de 4 mil contra pads, vias, trilhas e componentes de todas as camadas, e também entre as trilhas novas;
   - gerar um PNG de prévia por camada (Top, Int1, Int3, Int4, Int6) e mostrar ao usuário **antes** de aplicar.
4. **Aplicar via DelphiScript**, com `X2.EXE -RScriptingSystem:RunScript(...)` na instância aberta:
   - sobrescrever um `.pas` já registrado no `Placer.PrjScr` (ex.: `place6.pas`), porque um arquivo novo não é visto;
   - criar cada `IPCB_Track` com a `Net` atribuída e a `Layer` correta, dentro de `PCBServer.PreProcess/PostProcess`, registrando cada objeto no board;
   - gravar o log em arquivo a cada net;
   - **sem `ShowMessage`** e **sem salvar**: o usuário revisa e dá Ctrl+S.
5. **Verificar**:
   - fazer um novo dump e conferir a conectividade de cada net (todas as pontas ligadas, sem trilhas soltas) e o clearance;
   - pedir ao usuário para rodar o DRC (Clearance, Short-Circuit e Un-Routed Net com escopo `InNet('SRAM_*')`).
6. **Relatório** por etapa: nets roteadas por camada, vias novas (idealmente 0), comprimentos e pendências.

## O que NÃO fazer
- Não alterar o placement, os planos (Int2/Int5), os polígonos, as regras ou outras nets.
- Não remover as vias-in-pad existentes.
- Não fazer as duas etapas de uma vez.
- Não usar o Bottom sob o BGA.
