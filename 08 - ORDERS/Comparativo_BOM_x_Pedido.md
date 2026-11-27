# Comparativo — BOM enviada × Pedido Digi-Key (FPGAging Lite)

- **BOM enviada:** `05 - BOM/Bill of Materials-FPGAging_Lite digikey.xlsx` (75 linhas, coluna "qty 5" = 5 placas)
- **Retorno Digi-Key:** `08 - ORDERS/FPGAging Lite - ORDERS.xlsx` (88 linhas)
- Data da análise: 2026-11-25

Resumo: 46 itens comprados com o mesmo PN · 9 trocas com mesmo footprint · 5 trocas que exigem mudança de footprint/símbolo · 5 itens da BOM sem compra (ou com compra errada) · 1 quantidade insuficiente · 20 linhas que não são deste projeto.

---

## 1. Trocas com footprint compatível (só atualizar PN no esquemático/Schlib)

| Designadores | PN original | PN comprado | Diferença | Observação |
|---|---|---|---|---|
| C200, C212, C214, C218, C225, C227, C235, C237, C259, C601, C603, C605 (0,1 µF 16 V) **+** C107, C113, C209 … C823 (46×, 0,1 µF 25 V) **+** C300–C304, C308 (100 nF 10 V) | GRM155R71C104KA88J / GRM155R61E104KA87D / C0402C104K8RACTU | **GCM155R71H104KE02D** (500 pç) | 0,1 µF 50 V X7R 0402 | Três linhas consolidadas num só PN (60+230+30 = 320 necessários). Tensão e dielétrico iguais ou melhores. |
| C117, C711 | 885012105013 (2,2 µF 10 V X5R) | **GMC04X7R225K10NT** | 2,2 µF 10 V **X7R** 0402 | Melhor dielétrico. |
| C247 … C604 (16×) | GRM155R60J106ME05D | **GRM155R60J106ME15D** | 10 µF 6,3 V X5R 0402 | Só variante de série/espessura. |
| C201, C202, C215, C216, C228, C229, C238, C239 | GRM188R61A226ME15D | **GRM187R61A226ME15D** (100 pç) | 22 µF 10 V X5R 0603 | Variante de espessura, mesmo 0603. Qtd. 100 cobre também os 22 µF 35 V (ver seção 2). |
| C710, C807 | KGM05AR71E103KH (10 nF 25 V) | **GCM155R71H103KA55D** (100 pç) | 10 nF **50 V** X7R 0402 | — |
| C115 | GRM1555C1H101JA01D | **GCM1555C1H101JA16D** | 100 pF 50 V C0G 0402 | Versão automotiva. |
| C108 | GRM155R71H122KA01D | **C0402C122K5RACTU** (KEMET) | 1200 pF 50 V X7R 0402 | — |
| C116, C205, C211, C720, C801, C812, C818, C821, C822 | GRM155D81C475ME15J (4,7 µF 16 V X6S) | **C1005X5R1A475K050BC** (100 pç) | 4,7 µF **10 V** X5R 0402 | Tensão caiu de 16 V para 10 V. Todos estão em trilhos ≤ 5 V (5V, VDDD, 3.3V…), então está OK — só lembrar que a capacitância efetiva a 5 V cai bastante por DC bias (já acontecia com o original). |
| R104 | RC0402FR-071RL | **CRCW04021R00FKED** (Vishay) | 1 Ω 1 % 0402, 1/10 W | — |
| R905 | RC0402FR-072R2L | **CRCW04022R20FNED** (Vishay) | 2,2 Ω 1 % 0402, 1/10 W | — |
| U202 | REF3012AIDBZR | **REF3112AIDBZR** | 1,25 V, SOT-23-3 | Mesmo pinout e encapsulamento; REF31xx tem drift menor. Confirmar no datasheet a tensão mínima de entrada e capacitância de saída para o trilho usado. Esquemático (sheet 03) ainda aponta REF3012. |

## 2. Trocas que exigem mudança de footprint

| Designadores | Original | Comprado | Package | Observação |
|---|---|---|---|---|
| C100–C103, C208, C220, C232, C242 | C2012X5R1V226M125AC — 22 µF **35 V** X5R | **GRM187R61A226ME15D** — 22 µF **10 V** X5R | **0805 → 0603** | Não há linha própria no pedido; a compra de 100 pç do 22 µF 0603 (40+40 = 80 necessários) indica que este item foi absorvido. C100–C103 estão em 5V (entrada do TPS546) e C208/C220/C232/C242 em PD_BUS — 10 V é suficiente. |
| C206 | GRM188Z71A106KA73D — 10 µF 10 V X7R | **GCM21BR71A106KE22L** — 10 µF 10 V X7R | **0603 → 0805** | Sheet 02 (VDDD). |
| Q900 | SIS407DN-T1-GE3 — P-CH 20 V 25 A | **SIA477EDJT-T1-GE3** — P-CH 12 V 12 A | **PowerPAK 1212-8 → PowerPAK SC70-6** | Chave high-side do +5V_CSKB. 12 V / 12 A é suficiente para 5 V. **Conferir pinagem** — os pinos D/G/S do SC70-6 são diferentes do 1212-8. |
| Q901 | SIA436DJ-T1-GE3 — **N-CH** 8 V 12 A, SC70-6 | **SI2329DS-T1-GE3** — **P-CH** 8 V 6 A, SOT-23-3 (10 pç) | **SC70-6 → SOT-23-3** | ⚠️ **Polaridade trocada.** Q901 é o N-MOSFET que puxa o gate do Q900 (com R903/R904 100 k e R905). Um P-CH não funciona nessa posição. Nenhum N-CH foi comprado. Como Q901 só chaveia o gate, um N-CH de sinal (SOT-23, ex. família 2N7002/BSS138, Vgs(th) baixo) resolveria — mas é outra compra. |
| L100 | 744355147 (470 nH 30 A) | **IHLP2020BZERR47M01** (470 nH 11,5 A) | Würth → IHLP-2020 | Já aplicado no esquemático e na Schlib (há backups `*.bak-antes-IHLP2020`). Listado aqui só para registro. |

## 3. Itens da BOM que NÃO foram comprados (ou foram comprados errados)

| Designadores | PN da BOM | O que aconteceu | Ação sugerida |
|---|---|---|---|
| **C236** (5 pF C0G 0402) | *(BOM traz C1005X5R1A335K050BC — erro de PN)* | O PN errado na BOM fez a Digi-Key comprar **3,3 µF de novo** (linha 7 do pedido = duplicata da linha 5; 40 pç de 3,3 µF para 5 necessários). **Nenhum 5 pF foi comprado.** | Corrigir o PN de C236 na Schlib/esquemático e comprar 5 pF C0G 0402. |
| **C700, C701** (6,8 pF C0G **01005**) | GRM0225C1E6R8CA03L | Sem linha no pedido. Possível intenção: usar o 5,6 pF CC0402 (comprado 50 pç, só 10 necessários) → seria troca **01005 → 0402** e de valor. | Confirmar. Se for 5,6 pF/0402, recalcular a carga do X700 (16 MHz, CL = 8 pF) e mudar o footprint. |
| **C114** (1 µF **25 V** 0402) | GRM155R61E105KA12D | Sem linha própria. O 1 µF 6,3 V (JMK105BJ105KV-F) veio com 100 pç para 85 necessários — talvez a sobra cubra C114. | C114 está no AVIN do TPS546 (5 V). 6,3 V em 5 V funciona, mas com pouca margem e muita perda por DC bias. Preferível um 1 µF ≥ 10 V 0402. |
| **J901, J902** | ESQ-126-39-G-D (2× por placa) | Sem linha no pedido. | Confirmar se já há em estoque. |
| **Q901** (N-CH) | SIA436DJ-T1-GE3 | Ver seção 2 — substituto comprado é P-CH. | Comprar N-CH. |

## 4. Quantidade insuficiente

| Item | Necessário (5 placas) | Comprado | Observação |
|---|---|---|---|
| IS61WV204816ALL-12BLI (B600, B601) | 10 | **8** | Dá para **4 placas** completas. Pedido marcado "No Backorders Allowed" (estoque limitado). |

Todos os demais itens foram comprados em quantidade ≥ "qty 5".

## 5. Linhas do pedido que não pertencem ao FPGAging Lite

| # | PN | Descrição |
|---|---|---|
| 44 | SI2329DS-T1-GE3 | MOSFET P-CH 8 V SOT-23 *(ou substituto equivocado do Q901 — ver acima)* |
| 70 | 0734154680 | Conector SSMCX plug |
| 71 | MMCX-P-C-H-RA-CA1 | Conector MMCX plug R/A |
| 72 | 6702940 | Alicate desencapador automático |
| 73 | D2MQ-4L-105-1-L | Microchave SPDT |
| 74 | 44A0111-28-9 | Fio 28 AWG (15 ft) |
| 75 | B3P-VH | Header 3 pos 3,96 mm |
| 76 | 0151340402 | Cabo PicoBlade 4 vias 150 mm |
| 77 | 703W-00/04 | Entrada IEC C14 de painel |
| 78 | VHR-3M | Housing 3 pos 3,96 mm |
| 79 | LP5907SNX-3.3/NOPB | LDO 3,3 V 250 mA |
| 80 | FTSH-107-01-L-DV-K-A | **Duplicata** do J701 (linha 33) — 10 pç no total |
| 81 | FTSH-105-01-L-DV-K-A | Header 10 pos 1,27 mm |
| 82 | CL05C151JB5NNNC | 150 pF C0G 0402 (não há 150 pF no projeto) |
| 83 | LSM6DSVTR | IMU 6 eixos |
| 84 | TPS22916CNYFPR | Load switch |
| 85 | MK24-B-3-OE | Reed switch |
| 86 | RG_178_B/U | Cabo coaxial RG-178 (2 m) |
| 87 | BQ51003YFPR | Receptor de carga sem fio |
| 88 | BQ25150YFPR | Carregador Li-ion |

## 6. Itens da BOM do projeto que não estavam na lista enviada à Digi-Key

Presentes em `Bill of Materials-FPGAging_Lite.xlsx` mas fora da lista "digikey" (presumo que comprados em outro lugar/estoque — confirmar):
STM32L4R9ZIJ6 (U700), TPS65400RGZR (U200), TCA9511ADGKR (U900), MT25QU01GBBB8ESF-0SIT (U205), FT232HQ-REEL (U801), test points 5001 (TP700, TP701).

## 7. Inconsistências na BOM encontradas no caminho

- **C236**: PN de 3,3 µF num capacitor de 5 pF (causa do problema da seção 3).
- **R105**: descrição diz 4,99 kΩ **0,1 %** thin film AEC-Q200, mas o PN RMCF0402FT4K99 é **1 %** thick film. Foi comprado o de 1 %.
- **C109–C112, C245**: descrição cita GRM31CD80J107MEA8K, PN é GRT32EC70J107ME13L (ambos 1210, 100 µF 6,3 V — sem impacto).
- **USB4105-GF-A**: BOM diz "24P", Digi-Key diz "16P" — mesmo PN, apenas descrição.

## Pendências para atualizar o projeto

1. Atualizar PN (parâmetro **PN** na Schlib) das trocas da seção 1.
2. Trocar footprint de C100–C103, C208, C220, C232, C242 (0805 → 0603), C206 (0603 → 0805) e Q900 (1212-8 → SC70-6, conferir pinagem).
3. Resolver Q901 (comprar N-CH), C236 (5 pF), C700/C701 e C114.
4. Decidir se monta 4 placas ou compra mais 2 SRAM.
