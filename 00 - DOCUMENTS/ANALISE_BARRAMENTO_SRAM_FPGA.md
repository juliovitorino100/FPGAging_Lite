# Análise do barramento FPGA ↔ SRAM (U201 ↔ B600/B601)

Análise feita em 2026-12-15 sobre o `02 - PCB/PCB1.PcbDoc` salvo às 10:36 do mesmo dia (leitura do arquivo, sem dump ao vivo). Nada foi alterado no projeto. Usei a mesma metodologia do [`ANALISE_BARRAMENTO_MCU_FPGA.md`](ANALISE_BARRAMENTO_MCU_FPGA.md), com o mesmo stackup e o mesmo solver de campo.

## Conclusão

- **Não é preciso equalizar as trilhas.** O maior skew entre endereço e controle visto por uma SRAM é de **179 ps** (B600, A0 × A9), e nos dados é de **97 ps**. Os tempos da SRAM são de 7 a 12 ns, e esses skews equivalem a 1,5–2,5 % deles. O atraso de ida e volta numa leitura chega a **0,44 ns**. Ele entra como latência fixa no orçamento de leitura, não como skew.
- **Os três tempos com mínimo de 0 ns (tSA, tHA e tHD) não dependem do roteamento.** A margem deles tem que vir da lógica da FPGA, que não pode mudar endereço ou dado na mesma borda em que o WE sobe. Equalizar não resolveria isso, porque a diferença de Tco entre pinos e entre os bancos HP (47) e HD (46) da própria FPGA também entra na conta.
- **A largura de 4 mil é adequada**, como no barramento do MCU: 59 Ω na Int3/Int4 e 71 Ω no Top/Bottom, sem controle de impedância.
- **A topologia em cadeia funciona.** Os 23 sinais compartilhados vão da FPGA à SRAM mais próxima, passando pela via-in-pad da esfera dela sem stub, e seguem 402–534 mil até a outra SRAM. Na simulação, a borda é monotônica na SRAM próxima e o overshoot fica dentro dos limites da ISSI e da AMD.
- **Pontos de atenção** (ver "Pendências"):
  1. os planos **Int1 e Int5 sem net**, mesmo problema do barramento do MCU;
  2. empilhamento Int3/Int4, com destaque para **SRAM_WE × SRAM_D11 em 754 mil**;
  3. SRAM_A8 × SRAM_A11 lado a lado com o gap mínimo de 4 mil em 280 mil;
  4. trilhas duplicadas na SRAM_A9;
  5. SRAM_CS1/CS2 sem pull-up com PUDC_B em nível alto.

## O barramento

- **Duas SRAMs ISSI IS61WV204816ALL-12BLI** (2M × 16, assíncronas, 1,65–2,2 V, grau −12, BGA de 48 esferas com passo de 0,75 mm): B600 nos dados D0–D15 e B601 nos D16–D31. Alimentação na net `1.8V`.
- **FPGA**: banco 47 (**HP**) e banco 46 (**HD**), ambos com VCCO em `1.8V_FPGA`. Padrão LVCMOS18.
- **61 nets**:
  - 23 compartilhadas pelas duas SRAMs: A0–A20, OE e WE;
  - 38 ponto a ponto: D0–D31, CS1/CS2, UB1/LB1 e UB2/LB2.
- A FPGA gera todos os tempos, pelo próprio clock. Não há clock no barramento.

## Datasheet da SRAM (ISSI, rev. A3, 21/02/2023, grau −12, VDD de 1,65–2,2 V)

| Leitura | Valor | Escrita | Valor |
|---|---|---|---|
| tRC | 12 ns mín. | tWC | 12 ns mín. |
| tAA (acesso por endereço) | 12 ns máx. | tAW (endereço até o fim da escrita) | 9 ns mín. |
| tOHA (hold da saída após mudar o endereço) | 2,5 ns mín. | tSA (setup do endereço) | **0 ns** |
| tACE (CS) | 12 ns máx. | tHA (hold do endereço após o fim da escrita) | **0 ns** |
| tDOE (OE) / tBA (UB, LB) | 7 ns máx. | tPWE1 / tPWE2 (OE em nível baixo) | 9 / 12 ns mín. |
| tHZOE / tHZCE / tHZB | 0–6 ns | tSD (setup do dado até o fim da escrita) | 7 ns mín. |
| tLZCE | 3 ns mín. | tHD (hold do dado) | **0 ns** |
| | | tSCS / tPWB | 9 ns mín. |

- **Condições de teste**: transições de 1,5 ns, referência em VDD/2 e carga de 30 pF (fig. 1).
- **Capacitância dos pinos**: CIN = 6 pF máx. e CI/O = 8 pF máx.
- **Níveis DC**: VIH de 1,4 V, VIL de 0,4 V. Overshoot e undershoot AC: até VDD + 1,0 V e −1,0 V, com pulso < 10 ns. Máximo absoluto DC: de −0,5 a VDD + 0,5 V.
- **Força do driver em 1,8 V**: o datasheet não informa (VOH e VOL são dados só a 0,1 mA). O único IBIS publicado pela ISSI é o da versão BLL de 3,3 V, `61wv204816bll.ibs`, que dá ≈ 30 Ω de pull-down e ≈ 45 Ω de pull-up a 3,0 V, com rampa de 20–80 % em 0,25 ns sobre 50 Ω. Usei esses valores como **pior caso** na simulação. Em 1,8 V o driver deve ser mais fraco e mais lento.

## Estado medido no PCB

| Item | Valor |
|---|---|
| Nets conectadas | 61 de 61 |
| Largura | 4,0 mil em todas as 377 trilhas |
| Vias | 145, todas via-in-pad 13,8/7,9 mil: 61 na U201 e 84 nas SRAMs. **Nenhuma via no meio do caminho** |
| Camadas, ponto a ponto | Int4: 16 · Top: 14 · Int3: 8 · Bottom: 6 (uma camada por net) |
| Camadas, compartilhadas | 17 das 23 trocam de camada na via-in-pad da SRAM próxima |
| Comprimento total | 50,8 pol |
| SRAM mais próxima | B600 para 12 sinais (banco 47) e B601 para 11 (banco 46) |
| Tronco FPGA → SRAM próxima | 485 a 929 mil |
| Trecho até a SRAM distante | 402 a 534 mil (pior caso: A9) |

**Skew em cada SRAM** (atraso pelo tpd da camada mais o trecho de via):

| SRAM | Grupo | Comprimento | Atraso | Skew |
|---|---|---|---|---|
| B600 | endereço A0–A20 | 485 (A0) – 1376 mil (A9) | 74 – 253 ps | **179 ps** |
| B600 | controle (CS1, UB1, LB1, OE, WE) | 556 – 949 mil | 90 – 182 ps (WE 170) | 92 ps |
| B600 | dados D0–D15 | 601 – 1031 mil (D11) | 95 – 191 ps | **97 ps** |
| B601 | endereço A0–A20 | 487 – 1211 mil | 90 – 209 ps | 119 ps |
| B601 | controle (CS2, UB2, LB2, OE, WE) | 543 – 1335 mil (WE) | 85 – 241 ps | 156 ps |
| B601 | dados D16–D31 | 563 – 765 mil | 85 – 142 ps | **56 ps** |

A SRAM_D11 (1031 mil) é a mais longa dos dados por boa margem: as outras ficam entre 563 e 838 mil. Mesmo assim, está dentro do orçamento.

## Orçamento de timing

| Requisito da SRAM | Efeito do roteamento | Avaliação |
|---|---|---|
| tAW, tPWE1, tSCS, tPWB = 9 ns; tSD = 7 ns | skew ≤ 0,18 ns | consome no máximo 2,6 % (sobre tSD) |
| tAA = 12 ns (leitura) | ida e volta: 0,44 ns na B600 (A9 + D11) e 0,35 ns na B601 | latência fixa, a incluir no ponto de captura da leitura |
| tOHA = 2,5 ns | skew dos dados ≤ 0,1 ns | não interfere |
| **tSA = tHA = tHD = 0 ns** | o endereço ou o dado pode chegar até 0,15 ns **antes** do WE↑ (na B601, WE = 241 ps contra endereço a partir de 90 ps) | **a margem tem que vir do HDL**: mudar endereço e dado pelo menos ½–1 período de clock depois do WE↑ |

Como a FPGA gera os tempos em múltiplos do clock (10 ns a 100 MHz, ou fases de um MMCM), basta que o HDL nunca mude endereço ou dado na mesma borda em que o WE (ou o CS/UB/LB que encerra a escrita) sobe. Com isso, os 0,15–0,18 ns da placa ficam irrelevantes. Se o HDL fizer essas mudanças na mesma borda, a escrita falha mesmo com as trilhas equalizadas, porque a diferença de Tco entre os pinos da FPGA (bancos HP e HD diferentes) também entra. O DS930 não publica esse valor; ele aparece no relatório de timing do Vivado.

Para fechar o timing no Vivado, convém declarar os atrasos da placa nas restrições de I/O (`set_output_delay` / `set_input_delay`): de 74 a 253 ps em endereço e controle e de 85 a 191 ps nos dados. Os números por net estão nas tabelas abaixo.

## Largura e impedância

Mesmo stackup e mesmo resultado do barramento do MCU: com 4 mil, **59 Ω na Int3/Int4 e 71 Ω no Top/Bottom**. Para 50 Ω seriam ~6 mil por dentro e ~9 mil por fora.
- **ISSI**: não exige impedância nem casamento. Os tempos valem para uma carga de 30 pF. A carga real é menor:
  - endereço e controle: ~16 pF para a FPGA (duas entradas de 6 pF e ~3–4 pF de trilha);
  - dados: ~7–9 pF para a SRAM (entrada da FPGA de 3,1 pF no HP ou 4,75 pF no HD, mais a trilha).
- **AMD**: as regras de impedância do UG583 são para memória DDR. Valem as gerais: plano de referência sólido, sem cruzar divisões (itens 15–17).
- **Fabricação e resistência**: 4 mil é o mínimo da regra do projeto, e a pior trilha (A9, 1376 mil) tem ~0,17 Ω. As duas coisas são irrelevantes aqui.

## Integridade de sinal

Com as bordas rápidas do driver da SRAM, todas as trilhas se comportam como linha de transmissão. Simulei uma linha sem perdas com cargas reais (6,5 pF por SRAM e 3,6/5,25 pF na FPGA), em 1,8 V:

| Caso | Rs = 25 Ω | Rs = 40 Ω | Rs = 60 Ω |
|---|---|---|---|
| A9, cadeia, pior caso (tronco 841 Bottom + 534 Int4), tr = 0,5 ns | SRAM próxima: pico de 2,13 V, monotônica; distante: 2,19 V | 1,90 / 1,89 V | 1,81 V |
| WE, cadeia (929 + 406, Int3), tr = 0,5 ns | 2,07 / 2,17 V | 1,85 V | 1,80 V |
| D11, escrita (FPGA → SRAM, 1031 Int4), tr = 0,4 ns | 2,21 V | 1,87 V | 1,80 V |
| D11, leitura (SRAM → FPGA, banco 47 HP), tr = 0,4 ns | **2,38 V (VCCO + 0,58)** | 2,01 V | 1,80 V |
| D24, leitura (SRAM → FPGA, banco 46 HD, 563 Top), tr = 0,4 ns | 2,15 V | 1,87 V | 1,80 V |

- **Na cadeia não aparece degrau nem borda dupla na SRAM próxima.** O trecho entre as SRAMs leva ~70–105 ps, curto demais diante da borda.
- **Entradas da SRAM**: o pior pico, 2,21 V, fica abaixo do limite AC da ISSI (VDD + 1,0 V = 2,8 V por < 10 ns).
- **Entradas da FPGA no banco 47 (HP)**: no pior caso, a D11 chega a VCCO + 0,58 V durante ~0,3 ns, cerca de 2,5 % de um ciclo de 12 ns. A tabela 5 do DS930 aceita VCCO + 0,60 V por 6 % do UI e + 0,65 V por 2 %, então está dentro, mas é o ponto mais perto do limite. Esse caso pressupõe o driver da versão de 3,3 V. Com Rs = 40 Ω, o pico cai para + 0,21 V.
- **Banco 46 (HD)**: muito folgado (VCCO + 0,65 V por 100 % do UI).
- **Depois do pico**, a tensão não volta abaixo de 1,6 V. O VIH é de 1,17 V na FPGA e 1,4 V na SRAM, então não há chaveamento falso.

## Crosstalk

**Mesma camada.** Quase todos os pares paralelos têm gap de 10,8 mil ou mais. As exceções:

| Par | Gap | Trecho | Onde (mil) | NEXT estimado |
|---|---|---|---|---|
| SRAM_A8 × SRAM_A11 (Bottom) | **4,0 mil** | 280 mil | x 609–889, y 142–158, entre as SRAMs | Kb 14,4 % → ≈ 2,4 % (44 mV) com tr = 0,5 ns |
| SRAM_A10 × SRAM_A12 (Int4) | 4,0 mil | 16 mil | x 582–593, y 145–155 | desprezível |
| SRAM_A0 × SRAM_A7 | 7,2 mil | ~4 mil | — | desprezível |

**Int3 × Int4 empilhadas** (núcleo de 9 mil; com deslocamento 0, Kb = 10,2 %):

| Par | Trecho | Onde (mil) | NEXT com tr = 0,5 ns |
|---|---|---|---|
| **SRAM_WE (Int3) × SRAM_D11 (Int4)** | **754 mil**, deslocamento −0,5 mil | x 1087–1160, y 207–928 | ≈ 5,4 % (≈ 100 mV) |
| SRAM_D27 (Int4) × SRAM_A8 (Int3) | 477 mil | x 389–394, y 373–847 | ≈ 3,4 % (≈ 60 mV) |
| SRAM_WE (Int3) × SRAM_A15 (Int4) | 304 mil | x 612–915, y 181–184 | ≈ 2,2 % |
| SRAM_A12 (Int4) × SRAM_A18 (Int3) | 275 mil | x 593–865, y 150–156 | ≈ 2,0 % |
| SRAM_D6 × D5; SRAM_A9 × WE | 84–90 mil | — | < 1 % |

O FEXT é desprezível em todos os pares (≤ 0,2 %). A margem de ruído do LVCMOS18 é de ~0,4 V na SRAM (VIH de 1,4 V) e ~0,6 V na FPGA.

O ponto mais exposto é a **SRAM_WE**. Somando o pior caso, com D11 e D6 chaveando juntos numa leitura e A15 e A9 nos seus trechos, ela recebe até ~10 % (≈ 180 mV) com o WE em nível alto. Ainda cabe na margem, mas o WE é o strobe de escrita. Se for mexer no roteamento, ela é a primeira a afastar da D11 (≥ 12 mil de deslocamento reduz o Kb para 4,6 %).

## Pendências encontradas (fora a equalização)

1. **Int1 (PWR) e Int5 (PWR) sem net.** É o mesmo problema do barramento do MCU. Aqui, as 14 nets ponto a ponto do Top e as 16 da Int4, além dos troncos e trechos compartilhados nessas camadas, ficam referenciadas a cobre flutuante. Além disso, 17 nets trocam de camada na via-in-pad da SRAM próxima, então o retorno também troca de plano ali. Ao dar net aos planos (de preferência `1.8V`/`1.8V_FPGA` sob as SRAMs e o corredor, ou GND), garantir costura (vias de GND e capacitores de desacoplamento) perto das duas SRAMs.
2. **SRAM_WE × SRAM_D11 empilhadas em 754 mil.** É o pior acoplamento do barramento. Seguem-se D27 × A8 (477 mil), WE × A15 (304) e A12 × A18 (275). Todos são aceitáveis eletricamente, mas contrariam a regra de deslocamento ≥ 10 mil entre Int3 e Int4. A correção é opcional; se for fazer, comece por WE × D11.
3. **SRAM_A8 × SRAM_A11 com 4,0 mil de gap em 280 mil** no Bottom, entre as SRAMs. Atende ao DRC, mas abrir para ≥ 8 mil reduziria o Kb à metade.
4. **SRAM_A9 com trilhas duplicadas.** Há três segmentos da Int4, perto da B600 (x 935–977, y 161–180), com três cópias sobrepostas cada, somando ~100 mil a mais. Não há efeito elétrico, mas é limpeza a fazer: apagar as cópias e deixar uma de cada.
5. **SRAM_CS1/CS2 sem pull-up.** O R227 (1 k) prende o PUDC_B em `1.8V_FPGA`, e o UG860 diz: "When PUDC_B is High, internal pull-up resistors are disabled". Durante a configuração, CS1, CS2, WE e OE ficam flutuando: as SRAMs podem ficar selecionadas e as entradas CMOS em meio nível. Recomendo pull-ups de 10 k para `1.8V` em SRAM_CS1 e SRAM_CS2, e de preferência também em SRAM_WE. Isso já constava da varredura anterior e continua aberto no PCB.

## Recomendações de configuração (XDC/HDL)

- **Saídas da FPGA para a SRAM** (endereço, controle e dados na escrita): `IOSTANDARD LVCMOS18`, `SLEW SLOW` e `DRIVE 8`. O overshoot nas SRAMs fica abaixo de ~0,1 V, e as bordas continuam muito mais rápidas que os 9–12 ns dos tempos da SRAM.
- **HDL**: separar as mudanças de endereço e dado das bordas de subida do WE (ou do CS/UB/LB que encerra a escrita) por pelo menos ½–1 período de clock. Na leitura, capturar o dado no mínimo tAA + Tco + 0,44 ns + setup depois de mudar o endereço.
- **Vivado**: declarar os atrasos de placa das tabelas abaixo nas restrições de I/O.

## Tabelas por net

### Sinais compartilhados (endereço, OE, WE): cadeia FPGA → SRAM próxima → SRAM distante

| Net | U201 | Camadas | SRAM próxima | Tronco (mil) | Atraso (ps) | SRAM distante | Total (mil) | Atraso (ps) | Trecho entre SRAMs (mil) |
|---|---|---|---|---|---|---|---|---|---|
| SRAM_A0 | G25 | Bottom/Top | B600 A3 | 485 | 74 | B601 A3 | 890 | 155 | 405 |
| SRAM_A1 | W25 | Int3/Int4 | B601 A4 | 487 | 97 | B600 A4 | 894 | 176 | 408 |
| SRAM_A2 | J25 | Bottom | B600 A5 | 532 | 101 | B601 A5 | 943 | 163 | 412 |
| SRAM_A3 | K25 | Int3 | B600 B3 | 599 | 113 | B601 B3 | 1005 | 183 | 406 |
| SRAM_A4 | E24 | Bottom/Top | B600 B4 | 560 | 85 | B601 B4 | 966 | 167 | 406 |
| SRAM_A5 | V24 | Int3/Top | B601 C3 | 595 | 90 | B600 C3 | 1001 | 169 | 406 |
| SRAM_A6 | H24 | Bottom/Int4 | B600 C4 | 597 | 116 | B601 C4 | 1003 | 198 | 406 |
| SRAM_A7 | F21 | Bottom/Top | B600 D4 | 713 | 108 | B601 D4 | 1117 | 190 | 404 |
| SRAM_A8 | AD25 | Bottom/Int3 | B601 H2 | 777 | 144 | B600 H2 | 1202 | 228 | 425 |
| SRAM_A9 | AA24 | Bottom/Int4 | B601 H3 | 841 | 148 | B600 H3 | 1376 | 253 | 534 |
| SRAM_A10 | V25 | Int4/Top | B601 H4 | 699 | 106 | B600 H4 | 1119 | 191 | 420 |
| SRAM_A11 | E25 | Bottom/Top | B600 H5 | 699 | 106 | B601 H5 | 1113 | 189 | 414 |
| SRAM_A12 | Y25 | Int4/Top | B601 G3 | 668 | 101 | B600 G3 | 1117 | 191 | 449 |
| SRAM_A13 | AA25 | Bottom/Int4 | B601 G4 | 690 | 132 | B600 G4 | 1096 | 214 | 406 |
| SRAM_A14 | H25 | Int3/Top | B600 F3 | 642 | 97 | B601 F3 | 1048 | 176 | 406 |
| SRAM_A15 | U25 | Int4 | B601 F4 | 653 | 126 | B600 F4 | 1100 | 203 | 446 |
| SRAM_A16 | D25 | Bottom | B600 E4 | 663 | 121 | B601 E4 | 1068 | 182 | 404 |
| SRAM_A17 | AB25 | Int3/Int4 | B601 D3 | 607 | 118 | B600 D3 | 1013 | 197 | 406 |
| SRAM_A18 | U22 | Bottom/Int3 | B601 H1 | 874 | 153 | B600 H1 | 1280 | 232 | 406 |
| SRAM_A19 | N23 | Int3/Top | B600 G2 | 805 | 122 | B601 G2 | 1211 | 201 | 406 |
| SRAM_A20 | C25 | Bottom | B600 H6 | 707 | 128 | B601 H6 | 1110 | 209 | 402 |
| SRAM_OE | T25 | Bottom/Int3 | B601 A2 | 543 | 103 | B600 A2 | 949 | 182 | 406 |
| SRAM_WE | B22 | Int3 | B600 G5 | 929 | 170 | B601 G5 | 1335 | 241 | 406 |

### Sinais ponto a ponto (dados, CS, UB, LB)

| Net | U201 | SRAM | Camada | Comprimento (mil) | Atraso (ps) |
|---|---|---|---|---|---|
| SRAM_CS1 | B25 | B600 B5 | Int3 | 556 | 105 |
| SRAM_CS2 | U24 | B601 B5 | Top | 559 | 85 |
| SRAM_LB1 | J22 | B600 A1 | Top | 591 | 90 |
| SRAM_LB2 | R23 | B601 A1 | Int3 | 631 | 118 |
| SRAM_UB1 | H22 | B600 B2 | Int4 | 631 | 122 |
| SRAM_UB2 | P23 | B601 B2 | Bottom | 675 | 123 |
| SRAM_D0 | C22 | B600 B6 | Top | 625 | 95 |
| SRAM_D1 | E22 | B600 C5 | Bottom | 660 | 120 |
| SRAM_D2 | C23 | B600 C6 | Int4 | 623 | 120 |
| SRAM_D3 | D23 | B600 D5 | Int4 | 652 | 125 |
| SRAM_D4 | A24 | B600 E5 | Int3 | 701 | 131 |
| SRAM_D5 | B24 | B600 F5 | Int4 | 718 | 137 |
| SRAM_D6 | A23 | B600 F6 | Int3 | 751 | 139 |
| SRAM_D7 | B23 | B600 G6 | Top | 754 | 114 |
| SRAM_D8 | K23 | B600 B1 | Int4 | 601 | 117 |
| SRAM_D9 | L23 | B600 C1 | Top | 631 | 96 |
| SRAM_D10 | L25 | B600 C2 | Top | 627 | 95 |
| SRAM_D11 | A21 | B600 D2 | Int4 | 1031 | 191 |
| SRAM_D12 | M24 | B600 E2 | Top | 701 | 106 |
| SRAM_D13 | J23 | B600 F2 | Int4 | 719 | 137 |
| SRAM_D14 | L24 | B600 F1 | Int4 | 701 | 134 |
| SRAM_D15 | M21 | B600 G1 | Int4 | 838 | 158 |
| SRAM_D16 | T22 | B601 B6 | Top | 622 | 94 |
| SRAM_D17 | R22 | B601 C5 | Top | 690 | 105 |
| SRAM_D18 | R25 | B601 C6 | Int4 | 566 | 110 |
| SRAM_D19 | T23 | B601 D5 | Int4 | 658 | 126 |
| SRAM_D20 | P24 | B601 E5 | Top | 700 | 106 |
| SRAM_D21 | N25 | B601 F5 | Top | 711 | 108 |
| SRAM_D22 | P25 | B601 F6 | Int4 | 668 | 128 |
| SRAM_D23 | N24 | B601 G6 | Int4 | 742 | 141 |
| SRAM_D24 | AB24 | B601 B1 | Top | 563 | 85 |
| SRAM_D25 | AD24 | B601 C1 | Int4 | 606 | 117 |
| SRAM_D26 | AA23 | B601 C2 | Top | 625 | 95 |
| SRAM_D27 | AE24 | B601 D2 | Int4 | 678 | 130 |
| SRAM_D28 | AB23 | B601 E2 | Top | 713 | 108 |
| SRAM_D29 | V23 | B601 F2 | Bottom | 740 | 132 |
| SRAM_D30 | U23 | B601 F1 | Int3 | 765 | 142 |
| SRAM_D31 | AC25 | B601 G1 | Int3 | 680 | 127 |
