# Análise do barramento FMC MCU ↔ FPGA (U700 ↔ U201)

Análise feita em 2026-12-15 sobre o `02 - PCB/PCB1.PcbDoc` salvo às 10:36 do mesmo dia (leitura do arquivo, sem dump ao vivo). Nada foi alterado no projeto.

## Conclusão

- **Não é preciso equalizar as trilhas.** O maior skew de todo o barramento é de **104 ps** (MCU_A14 × MCU_A6). Isso dá 1,2 % de um ciclo de HCLK (8,33 ns a 120 MHz) e fica 10 a 40 vezes abaixo das incertezas que o próprio STM32 especifica nos pinos (de 1 a 3 ns). Serpentinas só acrescentariam comprimento, atraso e acoplamento.
- **A largura de 4 mil é adequada.** Nem o ST nem a AMD/Xilinx fazem exigência de largura, impedância ou casamento para um barramento assíncrono LVCMOS como este. A impedância fica em 59 Ω nas camadas internas e 71 Ω nas externas, sem controle. Isso é aceitável porque as trilhas são eletricamente curtas (≤ 1,02 pol).
- **O roteamento segue as boas práticas.** Cada net fica numa única camada, sem via no meio do caminho, com cantos a 45°. O espaçamento entre trilhas do barramento é de 3,6W ou mais, e todas as trilhas medem menos de 1 pol (a A6, com 1,02 pol, é a única no limite).
- **Três pontos pedem atenção.** Nenhum deles é causado pela largura nem pela falta de casamento (ver "Pendências"):
  1. os planos **Int1 (PWR) e Int5 (PWR) estão sem net**, e são a referência das trilhas MCU no Top e na Int4;
  2. o `pinagem_fpga_io.txt` está desatualizado em 4 nets;
  3. há trechos empilhados entre a Int3 e a Int4, com crosstalk desprezível.

## O barramento

- FMC assíncrono do STM32L4R9 (U700, UFBGA144), modo SRAM não multiplexado: `MCU_A[20:0]`, `MCU_D[15:0]`, `MCU_CS` (NE), `MCU_OE`, `MCU_WE`, `MCU_UB` e `MCU_LB` (NBL1/0). São 42 nets e não há clock (`FMC_CLK` não é usado) nem `NWAIT`.
- FPGA XCSU35P (U201), bancos HD 66/67 em `VCCO68_3.3V`; MCU em `VCC_MCU` = 3,3 V. O padrão de I/O é LVCMOS33 dos dois lados.
- HCLK máximo de 120 MHz (DS12023). As temporizações do FMC são programadas em ciclos de HCLK (ADDSET, DATAST e BUSTURN).

## Estado medido no PCB

| Item | Valor |
|---|---|
| Nets roteadas e conectadas | 42 de 42 |
| Largura | 4,0 mil em todas as 211 trilhas |
| Vias | 84, todas via-in-pad 13,8/7,9 mil (uma em cada ponta); **0 vias no meio do caminho** |
| Camadas | Int3: 19 nets · Top: 9 · Bottom: 9 · Int4: 5 (uma camada por net) |
| Comprimento total | 29,5 pol |
| Endereços A0–A20 | 542 (A14) a 1019 mil (A6); diferença de 477 mil → **skew de 104 ps** |
| Dados D0–D15 | 592 (D3) a 731 mil (D4); diferença de 139 mil → **skew de 43 ps** |
| Controle CS/OE/WE/UB/LB | 668 (OE) a 830 mil (LB); diferença de 162 mil → **skew de 52 ps** |

O atraso de cada net soma a trilha, com o tpd da camada, e o trecho de via até a camada de roteamento nas duas pontas (cerca de 170 ps/pol). O atraso interno dos encapsulamentos não entra na conta: o arquivo de pinagem da AMD traz `NA` para esta peça, e a dispersão típica dentro de um BGA de 0,8 mm é de dezenas de ps, o que não muda a conclusão.


## Largura e impedância

Stackup (Board6 do PcbDoc): 8 camadas com ~60 mil (1,53 mm) no total e cobre de 1,378 mil (1 oz).

| Camada | Referência | Dielétrico até a referência | Z0 com 4 mil | εeff | tpd |
|---|---|---|---|---|---|
| Top | Int1 (PWR) | PP 5,6 mil, Er 4,1, máscara 1 mil | 70,6 Ω | 3,20 | 152 ps/pol |
| Int3 | Int2 (GND) a 5,6 mil; Int5 a ~16 mil | PP 4,1 / núcleo 4,5 | 59,1 Ω | 4,22 | 174 ps/pol |
| Int4 | Int5 (PWR) a 5,6 mil; Int2 a ~16 mil | PP 4,1 / núcleo 4,5 | 58,5 Ω | 4,21 | 174 ps/pol |
| Bottom | Int6 (GND) | PP 5,6 mil, Er 4,1, máscara 1 mil | 70,6 Ω | 3,20 | 152 ps/pol |

Os valores vêm de um solver de campo 2D por diferenças finitas, com a geometria real do stackup, e não de fórmula fechada. Para chegar a 50 Ω seriam precisos ~6 mil na Int3/Int4 e ~9 mil no Top/Bottom.

Por que 4 mil está adequado:
- **ST (DS12023):** não pede impedância nem casamento para o FMC assíncrono. Os tempos são garantidos com CL = 30 pF. A carga real fica perto de 13 pF: até ~3 pF da trilha (2,2–3,0 pF/pol), 4,75 pF da entrada HD da FPGA (DS930) e 5 pF do pino do STM32 (CIO). Os tempos do datasheet, portanto, valem com folga.
- **AMD/Xilinx:** o UG583 só traz regras de largura, impedância e skew para interfaces de memória (DDR4, LPDDR4…). Para um barramento LVCMOS genérico, aproveitam-se as regras gerais de roteamento do mesmo capítulo: rotear sobre um plano de referência sólido, não cruzar divisões de plano e manter 30 mil das bordas do plano fora da região de breakout (UG583 v1.27, itens 15–17, p. 37–38). O UG861 alerta que `SLEW=FAST` pode gerar reflexões quando terminação e impedância não são tratadas; o padrão é `SLOW`.
- **Fabricação:** 4 mil é a largura mínima da regra do projeto (Width de 4 a 20 mil, Clearance de 4 mil). Dentro do BGA de 0,8 mm, com via-in-pad de 13,8 mil, o canal livre é de 17,7 mil e a trilha de 4 mil deixa 6,9 mil de cada lado.
- **Resistência:** 0,49 mΩ/quadrado em 1 oz. A pior trilha (A6, 255 quadrados) tem 0,13 Ω, desprezível para correntes de poucos mA.
- **Alargar fora do BGA não traz ganho aqui.** Ocuparia o corredor e aumentaria o acoplamento entre as trilhas, sem melhorar o timing.

## Orçamento de timing (STM32L4R9, DS12023 Rev 5, tabelas 105 e 107, CL = 30 pF)

| Parâmetro do STM32 | Valor | Comparação com o skew da placa (≤ 104 ps) |
|---|---|---|
| THCLK a 120 MHz | 8,33 ns | o skew é 1,2 % de um ciclo |
| tw(NE) / tw(NOE) / tw(NWE) | janela de −0,5 a +1 ns em cada borda | a incerteza do próprio STM32 é 1,5 ns, 15× o skew |
| tv(A_NE), leitura | endereço válido até 1 ns após NE↓ | 10× o skew |
| tv(Data_NE), escrita | dado válido até THCLK + 3 ns após NE↓ | 30× o skew |
| Setup do dado antes de NWE↑ (escrita, DATAST mínimo) | (2·THCLK − 1) − (THCLK + 3) = THCLK − 4 ≈ **4,3 ns** | o skew consome 2,4 % da janela |
| tsu(Data_NOE), leitura | 14 ns (mín.) | o tempo de voo, ≤ 0,19 ns, é 1,4 % disso |
| th(Data_NOE) / th(A_NOE) | 0 ns / 2·THCLK − 1 | o hold não é afetado: o skew é muito menor que 2·THCLK |

Como não há `NWAIT`, quem define a margem real é o **DATAST/ADDSET programado no firmware**. Ele precisa cobrir a latência da lógica da FPGA: sincronizador de NE/NOE/NWE, decodificação e Tco da saída LVCMOS33. São dezenas de ns, e o barramento da placa contribui com menos de 0,2 ns. Mesmo que a FPGA usasse a borda de NWE direto como clock de captura, a janela de 4,3 ns no pior caso (DATAST mínimo) seria 40× o skew.

## Integridade de sinal

Com bordas de 1 ns, o comprimento crítico (tr/6) é de ~0,96 pol na Int3/Int4. As trilhas estão no limite só com os drivers mais rápidos. Simulei uma linha sem perdas, com a fonte em rampa, Rs do driver e 6 pF de carga:

| Caso | tr = 0,5 ns | tr = 1 ns | tr = 2,5 ns |
|---|---|---|---|
| A6 (pior, Int3, 1019 mil), Rs = 25 Ω | pico de 4,16 V (+26 %) | 3,85 V (+17 %) | 3,48 V (+5 %) |
| A6, Rs = 40 Ω (8 mA / SLOW) | 3,52 V (+7 %) | 3,45 V (+5 %) | 3,35 V (+2 %) |
| A14 (mais curta, Top, 542 mil), Rs = 25 Ω | 3,82 V (+16 %) | 3,54 V (+7 %) | 3,39 V (+3 %) |

- Depois do pico, a tensão nunca volta abaixo de 3,0 V, bem acima do VIH de 2,0 V. Não há borda dupla, o que importa nos strobes NE/NOE/NWE.
- O DS930 (tabela 4) permite overshoot de VCCO + 0,65 V (3,95 V) durante 100 % do UI, e de até VCCO + 0,95 V durante 92 % do UI. Todos os casos ficam dentro. O undershoot simétrico do pior caso (−0,86 V por ~0,3 ns, ou seja, < 4 % de um UI ≥ 8,3 ns) também respeita o limite de undershoot da mesma tabela. As entradas do STM32 são FT, tolerantes a 5 V.
- **Não são necessários resistores série nem terminação.**

## Crosstalk

- **Mesma camada, entre trilhas do barramento:** o menor gap borda a borda em trecho paralelo é de **10,6 mil** (3,6W de centro a centro), o que atende à regra de 3W. O pior acoplamento é D8 × A17 na Int3, com ~0,49 pol. Com Kb = 4,6 %, o NEXT fica em ≈ 0,8 % (≈ 27 mV com bordas de 1 ns). Na Int3/Int4 o FEXT é praticamente nulo.
- **Com outras nets na mesma camada:** só a MCU_A10 passa perto de NetC711_2, com gap de 8,8 mil em 22 mil de trecho. É desprezível.
- **Int3 × Int4, trilhas empilhadas** (núcleo de 9 mil entre elas; com deslocamento 0, Kb = 10,2 %):

| Par | Trecho sobreposto | Onde (mil, origem da placa) | NEXT estimado (tr = 1 ns) |
|---|---|---|---|
| MCU_A8 (Int4) × MCU_A11 (Int3) | ~430 mil, quase coincidentes (−3,3 mil) | x 530, y 1728–2156 | ≈ 1,6 % (≈ 50 mV) |
| MCU_A20 (Int3) × MCU_D0 (Int4) | ~150 mil | x 815, y 1968–2120 | ≈ 0,5 % |
| MCU_D15 (Int4) × MCU_D5 (Int3) | ~120 mil | x 621–639, y 1781–1991 | ≈ 0,4 % |
| MCU_A1 (Int3) × FLASH_CLK (Int4) | ~120 mil | x 809–929, y 2367–2374 (sob a U700) | ≈ 0,4 % |
| MCU_A12 × A20, UB × D0, D1 × A12 | 50–90 mil cada | — | < 0,3 % |

Tudo fica muito abaixo da margem de ruído do LVCMOS33, que é de 0,4 V ou mais. Mesmo assim, contraria a regra combinada no roteamento ("não empilhar Int3/Int4; deslocamento ≥ 10 mil"). Com 12 mil de deslocamento, o Kb cai para 4,6 %. A correção é opcional; se for fazer, comece pelo par A8 × A11.

## Pendências encontradas (fora a equalização)

1. **Int1 (PWR) e Int5 (PWR) sem net.** No Board6, `PLANE2NETNAME` e `PLANE3NETNAME` estão como `(No Net)`, e cada plano tem uma única região de split plane cobrindo a placa inteira, também sem net. As 9 nets MCU do Top usam a Int1 como referência, e as 5 da Int4 usam a Int5. Se a placa for fabricada assim, essas camadas viram cobre flutuante e o retorno dessas trilhas fica indefinido, contrariando o UG583, itens 15–16. Antes da fabricação, definir a net dos planos e garantir que, no corredor U201↔U700, a região seja **uma só e contínua**, de preferência no trilho do próprio barramento (3,3 V, `VCCO68_3.3V`/`VCC_MCU`), sem divisão sob as trilhas e com desacoplamento perto das duas pontas. A outra opção é trocar esses trechos para camadas referenciadas a GND.
2. **`00 - DOCUMENTS/FPGA/pinagem_fpga_io.txt` está desatualizado.** O PCB e a folha 04 (salva em 2026-12-11) concordam entre si, mas o TXT ainda tem a pinagem anterior em 4 nets. O XDC ainda está para ser feito e precisa seguir o PCB e o esquemático:

   | Net | No TXT | No PCB e na folha 04 |
   |---|---|---|
   | MCU_A1 | L4 | **F1** |
   | MCU_A5 | F1 | **L4** |
   | MCU_A20 | J1 | **J3** |
   | MCU_UB | J3 | **J1** |

   A tabela do `PINAGEM_MCU_PROPOSTA.md` também ficou antiga: as camadas e comprimentos de A1, A2, A5, A6, A20, LB e UB mudaram depois de 2026-12-05.
3. **Empilhamento Int3/Int4**, descrito acima: opcional.

## Recomendações de configuração (firmware/XDC)

- **FPGA, bancos 66/67:** `IOSTANDARD LVCMOS33`, `SLEW SLOW` (padrão) e `DRIVE 8` (ou 4) nas saídas MCU_D*. O timing do FMC não precisa de borda rápida, e isso deixa o overshoot abaixo de ~7 %.
- **STM32:** GPIO do FMC em velocidade *High* (OSPEEDR = 10), com tr ≤ 2,5 ns a 10 pF, já atende o FMC assíncrono. *Very high* (OSPEEDR = 11) dá bordas mais rápidas, que só aumentam o overshoot; vale a pena apenas se o firmware usar ADDSET/DATAST mínimos a 120 MHz.
- **FMC:** dimensionar ADDSET/DATAST/BUSTURN pela latência da lógica da FPGA, porque não há NWAIT. A placa não impõe restrição nenhuma.

## Tabela por net

| Net | Grupo | U201 | U700 | Camada | Comprimento (mil) | Atraso (ps) |
|---|---|---|---|---|---|---|
| MCU_A0 | endereço | E1 | E3 | Bottom | 827 | 146 |
| MCU_A1 | endereço | F1 | E2 | Int3 | 912 | 167 |
| MCU_A2 | endereço | C1 | E1 | Int3 | 999 | 182 |
| MCU_A3 | endereço | L3 | E5 | Top | 762 | 116 |
| MCU_A4 | endereço | L1 | F3 | Bottom | 762 | 136 |
| MCU_A5 | endereço | L4 | F4 | Int3 | 825 | 152 |
| MCU_A6 | endereço | AA2 | G5 | Int3 | 1019 | 186 |
| MCU_A7 | endereço | V2 | J6 | Top | 711 | 108 |
| MCU_A8 | endereço | Y1 | M7 | Int4 | 635 | 122 |
| MCU_A9 | endereço | R3 | H6 | Top | 731 | 111 |
| MCU_A10 | endereço | AC1 | L7 | Top | 687 | 104 |
| MCU_A11 | endereço | AB2 | M8 | Int3 | 674 | 126 |
| MCU_A12 | endereço | K4 | F12 | Int4 | 586 | 114 |
| MCU_A13 | endereço | P1 | F7 | Bottom | 636 | 117 |
| MCU_A14 | endereço | M1 | F10 | Top | 542 | 82 |
| MCU_A15 | endereço | M4 | F8 | Top | 699 | 106 |
| MCU_A16 | endereço | P4 | G11 | Int3 | 605 | 114 |
| MCU_A17 | endereço | R4 | G9 | Int3 | 667 | 124 |
| MCU_A18 | endereço | U4 | G10 | Int4 | 661 | 127 |
| MCU_A19 | endereço | G1 | B3 | Int3 | 773 | 143 |
| MCU_A20 | endereço | J3 | D3 | Int3 | 846 | 156 |
| MCU_D0 | dados | K1 | G8 | Int4 | 631 | 122 |
| MCU_D1 | dados | M3 | G7 | Int3 | 699 | 130 |
| MCU_D2 | dados | G3 | C8 | Int3 | 681 | 127 |
| MCU_D3 | dados | H1 | B8 | Int3 | 592 | 111 |
| MCU_D4 | dados | N3 | G6 | Top | 731 | 111 |
| MCU_D5 | dados | U1 | K7 | Int3 | 632 | 118 |
| MCU_D6 | dados | T1 | J7 | Int3 | 623 | 117 |
| MCU_D7 | dados | AA1 | L8 | Int3 | 630 | 118 |
| MCU_D8 | dados | R1 | H7 | Int3 | 622 | 117 |
| MCU_D9 | dados | AB1 | M9 | Int3 | 598 | 113 |
| MCU_D10 | dados | U2 | J8 | Bottom | 635 | 117 |
| MCU_D11 | dados | AD1 | M10 | Top | 593 | 90 |
| MCU_D12 | dados | U3 | K8 | Bottom | 678 | 123 |
| MCU_D13 | dados | P3 | H10 | Bottom | 592 | 110 |
| MCU_D14 | dados | T4 | H9 | Bottom | 667 | 121 |
| MCU_D15 | dados | V3 | H8 | Int4 | 693 | 132 |
| MCU_CS | controle | K3 | E7 | Bottom | 699 | 126 |
| MCU_LB | controle | D1 | A2 | Int3 | 830 | 153 |
| MCU_OE | controle | J2 | C7 | Top | 668 | 101 |
| MCU_UB | controle | J1 | C4 | Int3 | 731 | 136 |
| MCU_WE | controle | H3 | D7 | Bottom | 712 | 128 |
