# Proposta: oscilador da FPGA, troca de MCU_A18/MCU_D15 e varredura da pinagem da U201

Data: 2026-12-07 (proposta). Itens 1, 3 e 4 aplicados em 2026-12-09; ver a seção "Aplicado em 2026-12-09" no fim.

**Base:** `02 - PCB/PCB1.PcbDoc` salvo em 2026-12-07 às 13:41. A leitura foi feita no arquivo, não no Altium aberto. As coordenadas estão em mil e são relativas à origem da placa, como no Altium. Figura: `PROPOSTA_OSCILADOR_E_PINOS.png`.

## Resumo

| # | Achado | Gravidade | Proposta |
|---|---|---|---|
| 1 | Nenhum clock chega à FPGA. | Alta | Oscilador de 100 MHz no A10 (seção 2). |
| 2 | UART do banco 68: U901/U902 com VCCB = 1,8 V num banco de 3,3 V, e os dois com DIR = VCCA. | Alta | Seção 3.2. |
| 3 | MCU_A18 em T3 = SMBALERT, ativo antes da configuração. | Média | Mover para **U4** (seção 1). |
| 4 | MCU_D15 em V1 = I2C_SDA, ativo antes da configuração. | Média | Mover para **V3** (seção 1). |
| 5 | CFG_FCS_B, CFG_D2 e CFG_D3 sem pull-up. | Média | Três resistores (seção 3.3). |
| 6 | PUDC_B em nível alto: I/Os flutuam na configuração, e SRAM_CS1/CS2/WE/OE e FLASH_CS não têm pull-up. | Média | Seção 3.4. |
| 7 | PROGRAM_B com pull-up de 10k (R225). O recomendado é 4,7k. | Baixa | Trocar R225. |
| 8 | Pinos analógicos ADxP/N do banco 67 usados no barramento do MCU. | Informação | Seção 3.5. |

## 1. MCU_A18 e MCU_D15 (banco 66)

**Motivo** (UG580 v1.10.1, tabela 1-2):
- I2C_SCLK, I2C_SDA e SMBALERT ficam **ativos antes da configuração**. Nesse período, esses pinos só devem ser usados para I2C.
- O SMBALERT é uma saída. Hoje ele está na mesma net que o A18, que é uma saída do STM32.
- Depois da configuração, os três viram I/O comum, desde que I2C_EN = 0.

**Esferas escolhidas:** U4 e V3. São I/O comum do banco 66 (1,8 V). Não são GC, HDGC, VRP, AD nem pinos de configuração, e não estão na lista de esferas excluídas por colidir com pads do Bottom (H2, N2, M2, P2, W1, H5, E2, W3).

| Net | Esfera atual | Pino atual | **Esfera nova** | **Pino novo** | Camada | Vias no meio | Comprimento (mil) | Folga mínima |
|---|---|---|---|---|---|---|---|---|
| MCU_A18 | T3 | IO_L35N_SMBALERT_66 | **U4** | **IO_L37P_66** | Int4 | 0 | 617 → 661 | 13,4 mil (Int4 × vias D14/D12) |
| MCU_D15 | V1 | IO_L34P_I2C_SDA_66 | **V3** | **IO_L36P_66** | Int4 | 0 | 630 → 693 | 5,7 mil (Int4 × via MCU_A7 em V2) |

Os comprimentos continuam dentro das faixas dos grupos:
- endereços: 541 a 934 mil;
- dados: 591 a 730 mil.

A via nova em V3 fica a 6,5 mil do pad C267.1 (GND, Bottom). A regra é 4 mil, e todas as folgas passam.

### Alterações no PCB

**MCU_A18:**
- U201.T3 → sem net. Apagar a via-in-pad em (656.3, 1549.5).
- U201.U4 → MCU_A18. Criar via-in-pad de 13,8/7,9 mil em (624.8, 1518.0).
- Int4, trilha de 4 mil: (624.8, 1518.0) → (656.3, 1549.5).
- O trecho atual (656.3, 1549.5) → (670.9, 1564.1) e a vertical continuam como estão.

**MCU_D15:**
- U201.V1 → sem net. Apagar a via-in-pad em (593.3, 1612.5) e o trecho (593.3, 1612.5) → (607.9, 1627.1).
- U201.V3 → MCU_D15. Criar via-in-pad em (593.3, 1549.5).
- Int4: (593.3, 1549.5) → (607.9, 1564.1) → (607.9, 1627.1). Esse ponto final emenda na vertical que já existe.

### Alterações no esquemático e nos documentos

- Folha 04: passar o label MCU_A18 do pino T3 para o U4, e o MCU_D15 do V1 para o V3.
- Pôr marcador de no-ERC em T3, V1 e W1.
- Atualizar `FPGA/pinagem_fpga_io.txt`.

### O que fica livre

T3 (SMBALERT), V1 (I2C_SDA) e W1 (I2C_SCLK) ficam sem conexão.
- Opcional: levar W1 e V1 a test points. Assim dá para ler o SYSMON por I2C sem bitstream.

## 2. Oscilador

### Opção A (recomendada): CMOS de 3,3 V no A10 (IO_L22P_HDGC_68)

**Por que o A10:**
- O A10 fica na coluna externa da BGA. A trilha vai no Top até o oscilador, com uns 0,15 pol e nenhuma via.
- A área à direita da U201 está livre em todas as camadas. Isso vai de x ≈ 1165, a borda do corpo da U201, até x ≈ 1365, onde estão R303/R310/C300. Na faixa y ≈ 1150 a 1650 não há cobre nem pads.
- O banco 68 tem VCCO de 3,3 V. Clock single-ended em HDGC tem que entrar pelo lado P (UG861), e o A10 é o lado P.
- Pinos HDGC acessam direto os buffers globais (BUFG), segundo o UG575. Para usar MMCM ou PLL, o clock passa pelo BUFG.

**Componente:** **DSC1001DI2-100.0000** (Microchip), da mesma família MEMS do DSC1123 da XEM8320.
- 4 pinos: 1 STANDBY#, 2 GND, 3 OUT, 4 VDD.
- VDD de 1,8 a 3,3 V.
- STANDBY# em aberto ou em nível alto deixa a saída ligada.
- Não consegui abrir o datasheet do DSC1001 (DS20005529), então a decodificação do sufixo `DI2` precisa ser conferida. No DSC1123, conferido no datasheet, DI2 quer dizer 2,5×2,0 mm, −40 a 85 °C e ±25 ppm.

**Circuito** (designador sugerido Y200, net FPGA_CLK100):
- VDD (pino 4) ← **3.3V_FPGA**, com 100 nF junto ao pino. Use o 3.3V_FPGA, antes do shunt R318: assim a corrente do oscilador não entra na medida do VCCO68, e ele sobe junto com o VCCO_68, sem alimentar a FPGA pelo pino.
- STANDBY# (pino 1): pull-up de 10k para 3.3V_FPGA, ou deixar em aberto.
- OUT (pino 3) → R de 33 Ω em série, 0402, junto ao oscilador → U201.A10.
- Posição indicativa: centro em (1260, 1329), no Top.
- Criar o símbolo no Schlib com o parâmetro PN, e o footprint de 2,5×2,0 mm no PcbLib.

**XDC e SYSMON:**
```
set_property PACKAGE_PIN A10 [get_ports clk100]
set_property IOSTANDARD LVCMOS33 [get_ports clk100]
create_clock -period 10.000 -name clk100 [get_ports clk100]
```
Para o SYSMON: DCLK = 100 MHz com divisor ≥ 20 dá ADCCLK = 5,0 MHz, dentro do máximo de 5,2 MHz (DS930).

### Opção B: DSC1123DI2-100.0000 (LVDS) no par GC do banco 47 (F23 = P, E23 = N)

**Funciona eletricamente:**
- O banco 47 é HP com VCCO de 1,8 V, e aceita LVDS com terminação interna (UG861).
- Datasheet do DSC1123: pinos 1 EN, 2 NC, 3 GND, 4 OUT+, 5 OUT−, 6 VDD. VDD de 2,25 a 3,6 V, até 32 mA. Precisa de 0,1 µF no pino 6, e o EN em aberto mantém a saída ligada.

**Problema de roteamento:**
- O par sai da linha 23. Todas as esferas das linhas 22 a 25, nas colunas A a E, estão ocupadas pela SRAM, com trilhas nas 4 camadas.
- Levar o par para fora exige refazer parte do roteamento da SRAM, que hoje tem 0 vias.

Só vale a pena se for preciso ir direto do GC ao MMCM ou usar LVDS.

## 3. Varredura dos pinos da U201

Foram conferidos os 625 pads da U201 no PCB, contra `xcsu35psbvb625pkg.csv`, o UG860 v1.1, o UG580, o UG575, o UG861 e o DS930 v1.2.

### 3.1 Pinos multifunção do banco 66 usados pelo MCU

**Com conflito:** T3 (SMBALERT) e V1 (I2C_SDA). Ver a seção 1.

**Sem conflito:**
- São os pinos de configuração usados pelo barramento do MCU: AA2/T1 (D05/D04_OSPID), AC1/AD1/U3 (D10/D08/D09_OSPID), P3 (OSPI_RST_B), T4 (CSI_B), AB2 (BUSY), R4 (FCS1_B) e R3 (PERSTN0_B).
- No modo Master SPI x4, os pinos D/OSPI, OSPI_RST_B e FCS1_B ficam em alta impedância e são ignorados (UG860, tabela 26). CSI_B e BUSY só têm função nos modos escravos (tabela 27).
- O PERSTN0_B só tem função com PCI Express (UG575).
- **Condição:** manter M[2:0] em SPI e não habilitar o EMCCLK (o AE2 está livre).

### 3.2 UART do banco 68: U901/U902 (SN74AXC1T45)

**Ligações atuais:**
- C9 → U901.B (pino 4).
- B9 → U902.B.
- Nas duas, VCCB (pino 6) = **1.8V**, VCCA = 3.3V_FPGA e DIR (pino 5) = **3.3V_FPGA**.

**Problemas:**
- **Nível:** o banco 68 é de 3,3 V. Uma entrada LVCMOS33 em banco HD pede VIH ≥ 2,0 V (DS930, tabela 10), e o lado B do tradutor entrega 1,8 V.
- **Direção:** com DIR = VCCA, os dois tradutores vão de A para B, ou seja, do J900 para a FPGA.
  - Segundo `pinagem_fpga_io.txt`, o B9 é o FPGA_TX. Então U902 e FPGA disputam o B9, e o TX não chega ao J900.

**Correção:**
- VCCB de U901/U902 → 3.3V_FPGA. A alternativa é mover a UART para um banco de 1,8 V.
- DIR do tradutor do TX → GND (B para A).

**Observações:**
- No PCB, as nets se chamam NetU201_C9 e NetU201_B9. Os labels FPGA_RX/FPGA_TX não chegam ao PCB.
- A folha 09 tem alterações de hoje ainda sem commit. Confira antes de mexer.

### 3.3 Configuração (banco 0)

**Faltam pull-ups.** O UG860 (tabela 28) pede:

| Pino | Net | Recomendação | Hoje |
|---|---|---|---|
| RDWR_FCS_B (G12) | CFG_FCS_B | 4,7k para VCCO_0 (2,4k recomendado) | sem pull-up |
| D02 (F12) → U205.9 (W#/DQ2) | CFG_D2 | 4,7k para VCCO_0 | sem pull-up |
| D03_READY (E11) → U205.1 (HOLD#/DQ3) | CFG_D3 | 4,7k para VCCO_0 | sem pull-up |
| PROGRAM_B (E12) | SW_PROGRAM | 4,7k | 10k (R225) |

Proposta: 3 resistores 0402 para o rail **1.8V**, junto à U205: 2,4k no FCS_B e 4,7k em D2 e D3. O rail 1.8V é o mesmo do VCCO_0, só que antes do shunt R302 de 10 mΩ.

**O que está ok:**
- **M[2:0] = 010:** R230 para GND, R228 de 1k para 1.8V_FPGA e R229 para GND. Isso é Master SPI_32, o modo certo para a flash de 1 Gbit (UG860, tabela 25). NP200, NP201 e NP203 permitem passar para JTAG (101).
- **INIT_B e DONE:** 4,7k para 1.8V.
- **POR_OVERRIDE:** em GND.
- **U205** (MT25QU01GBBB8ESF, peça de 1,8 V): alimentada em 1.8V, compatível com o VCCO_0.

### 3.4 PUDC_B em nível alto e linhas de seleção sem pull-up

**Situação:**
- R227 (1k para 1.8V_FPGA) está montado, e NP202 (para GND) não.
- Com PUDC_B alto, do power-up até o fim da configuração todas as I/Os ficam em alta impedância e **sem pull-up**.
- SRAM_CS1, SRAM_CS2, SRAM_WE, SRAM_OE e FLASH_CS não têm pull-up externo. Nesse período, as SRAMs e a W25Q128 podem ser selecionadas ou escritas por ruído.

**Por que importa:** se o experimento ler o estado de power-up da SRAM, ou se ela guardar dados entre reconfigurações, uma escrita espúria aqui estraga o dado.

**Correções possíveis:**
- **(a)** Inverter o strap: montar NP202 (1k para GND) e tirar R227. Isso liga os pull-ups internos de todas as I/Os durante a configuração.
- **(b)** Pull-ups externos de 10k: SRAM_CS1, SRAM_CS2 e SRAM_WE para 1.8V, e FLASH_CS para 3.3V_FPGA.

### 3.5 Outros pontos conferidos

- **Pinos analógicos do banco 67:** o barramento do MCU usa AD9P, AD10P/N, AD12P/N, AD14P/N e AD15P. Esses canais auxiliares do SYSMON ficam indisponíveis.
- **Tensões dos bancos:**

| Banco | VCCO | Dispositivo |
|---|---|---|
| 0 | 1,8 V | flash U205 (1,8 V) |
| 46/47 | 1,8 V | SRAMs (1,65 a 2,2 V) |
| 66/67 | 1,8 V | VCC_MCU (1,8 V) |
| 68 | 3,3 V | W25Q128JV |
| 45/65 | 1,8 V | sem sinais |

- **GC/HDGC:** todos livres, então o A10 está disponível.
- **VRP_47 (H23):** livre. LVCMOS18 não usa DCI.
- **VREF_47 (L20):** em aberto, o que é permitido para padrões sem VREF (UG861).
- **QBC/DBC do banco 47:** usados pela SRAM como I/O comum, o que é permitido.
- **DXP/DXN:** em GND (UG575: "When not used, tie to GND").
- **VP/VN e VREFN:** em GNDADC. O VREFP vem da REF3012.
- **JTAG:** direção dos tradutores correta. A U803 do TDO tem DIR = GND (B para A), e U802, U804 e U805 têm DIR = VCCA.
- **Alimentação:** nenhum pino de GND ou VCC com net errada.

## Antes de aplicar

- Rodar o dump ao vivo (dump.pas) e repetir a checagem de folga das seções 1 e 2. Esta checagem usou o arquivo salvo às 13:41.
- Conferir no datasheet do DSC1001 o sufixo DI2, a pinagem do encapsulamento de 2,5×2,0 mm e a corrente a 100 MHz e 3,3 V.

## Aplicado em 2026-12-09

### Itens 3 e 4: MCU_A18 → U4 e MCU_D15 → V3

- Aplicados na folha 04 e no PCB, como descrito na seção 1.
- O primeiro ECO usou uma compilação desatualizada e devolveu as nets para T3 e V1. O segundo ECO corrigiu isso, e T3, V1 e W1 estão sem net.

### Item 1: oscilador, versão final com DSC1123 (LVDS)

Primeiro foi aplicada a opção A, com o DSC1001 CMOS no A10. No mesmo dia ela foi trocada pelo **DSC1123DI2-100.0000T**, que é a peça já em compra. Nenhuma outra peça é aceita.

**Ligação:**
- Par diferencial **A10 = IO_L22P_HDGC_68** (FPGA_CLK100_P) e **A9 = IO_L22N_HDGC_68** (FPGA_CLK100_N).
- Entrada LVDS_25 no banco 68 (HD, VCCO de 3,3 V).
- Esse uso é permitido: o UG861 (tabela 48 e nota 1 da tabela 60) e o DS930 (tabela 26, nota 1) aceitam LVDS_25 de entrada em banco HD com qualquer VCCO, desde que **sem terminação interna**. Banco HD não tem DIFF_TERM.
- Por isso há terminação externa de **100 Ω (R231, RMCF0402FT100R)** entre P e N, junto à FPGA.

**Níveis, com acoplamento direto (sem capacitor):**

| Parâmetro | DSC1123 | Spartan US+ (LVDS_25, HD) |
|---|---|---|
| Modo comum | VOS de 1,125 a 1,4 V | VICM de 0,3 a 1,425 V |
| Amplitude | 350 mV típico | VIDIFF de 100 a 600 mV |
| Tensão no pino | até ~1,6 V | VIN de −0,2 a VCCO + 0,2 = 3,5 V |

- Tudo está dentro da especificação. No pior caso do VOS, a folga até o máximo do VICM é de só 25 mV.
- Comparação com a referência FPGAging/XEM8320: lá o clock entra num banco de 1,2 V (DDR4), onde ~1,6 V excede VCCO + 0,2. Por isso eles usam acoplamento por capacitor e um divisor que recria o nível de 0,6 V. Aqui isso não é necessário.
- Se for preciso ganhar margem no modo comum, dá para acrescentar o mesmo esquema: 2 capacitores de 0,1 µF e um divisor por perna a partir do 3.3V_FPGA, centrado em ~1,2 V.

**Datasheet do DSC1123:**
- Pinos: 1 EN (pull-up interno de 40k; em aberto, a saída fica ligada), 2 NC, 3 GND, 4 OUT+, 5 OUT−, 6 VDD.
- Corrente: 32 mA no máximo.
- 0,1 µF no pino 6.
- Sufixo: D = 2,5×2,0 mm, I = −40 a 85 °C, 2 = ±25 ppm, T = fita e rolo.

**Biblioteca:**
- O símbolo `IC MEMS OSC XO 100.0000MHZ LVDS SMD` tinha os pinos 4 e 5 trocados (/CLK no 4). Agora o pino 4 é CLK e o 5 é /CLK, conforme o datasheet e a XEM8320 (U42).
- O PN agora é DSC1123DI2-100.0000T.
- O footprint `VDFN6_2.5X2_MCH` foi mantido. Pads de 0,65×0,85 mm e 0,25×0,85 mm, com passo de 0,825 mm, conferidos com o datasheet.

**Folha 05:**
- U206 = DSC1123, com EN e VDD em 3.3V_FPGA, GND em GND e NC em aberto. C292 de 0,1 µF junto ao VDD.
- R231 = 100 Ω entre FPGA_CLK100_P e FPGA_CLK100_N.
- Labels FPGA_CLK100_P em A10 e FPGA_CLK100_N em A9.
- Nota 5 e textos atualizados.

**PCB** (figura `OSCILADOR_APLICADO.png`):
- **Por que o Bottom:** no Top, à direita da BGA, a ordem OUT+/OUT− do oscilador fica espelhada em relação a A10/A9, e as trilhas se cruzariam. No Bottom, o espelhamento alinha os pinos.
- **Posições:**

| Peça | Lado | Posição (mil) | Rotação |
|---|---|---|---|
| U206 | Bottom | (1240, 1360,5) | 180 |
| R231 | Bottom | (1160, 1344,8) | 270 |
| C292 | Bottom | (1229,2, 1440) | 180 |

- O R231 tem os pads sobre as próprias trilhas do par, a ~31 mil das esferas. Ele fica fora da área da BGA para não pôr silk sobre os pads de C275/C288.
- **Vias:** via-in-pad de 13,8/7,9 mil em A10 e A9.
- **Par:** P e N no Bottom, retos, com 6 mil de largura e passo de 31,5 mil, de A10/A9 até os pinos 4 e 5 do U206.
- **Alimentação:** 3.3V_FPGA em 10 mil, do pino 6 ao pino 1 (EN) e ao C292. GND em 10 mil, com 2 vias.
- **Checagem no dump ao vivo:**
  - folga mínima de 11,0 mil contra objetos de outra net (a regra é 4 mil);
  - nenhum silk sobre pad;
  - o silk do próprio footprint do U206 fica a 1,7 mil dos seus pads.
- **Pendente:** o 3.3V_FPGA do oscilador continua sem ligação ao resto do trilho, como o restante desse trilho na placa.

**XDC:**
```
set_property PACKAGE_PIN A10 [get_ports clk100_p]
set_property PACKAGE_PIN A9  [get_ports clk100_n]
set_property IOSTANDARD LVDS_25 [get_ports {clk100_p clk100_n}]
create_clock -period 10.000 -name clk100 [get_ports clk100_p]
```
Use IBUFDS (DIFF_TERM = FALSE, que é o padrão) seguido de BUFG/MMCM. Para o SYSMON, DCLK = 100 MHz com divisor ≥ 20.
