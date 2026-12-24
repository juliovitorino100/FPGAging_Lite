# Revisão geral do FPGAging_Lite

Data: 2026-12-23. Base: `PCB1.PcbDoc` salvo em 2026-12-23 às 16:13:24 (MD5 `ec4598be…`) e as 10 folhas do projeto. O Altium aberto não tinha alterações pendentes. Coordenadas em mil, relativas à origem da placa. A revisão não alterou o projeto; a correção do item 2 veio depois (ver "Decisões").

## 1. Parecer

**Não fabricar ainda. Pode fabricar após correções.**

- **A FPGA parte em 1,00 V**, acima do máximo absoluto de VCCBRAM e VCCINT_IO. É intencional (envelhecimento) e o dono aceitou o risco; não impede a fabricação.
- **O I2C do conector CSKB está com SDA e SCL trocados.** Exige mudar esquemático e PCB.
- **A entrada de 5 V não tem margem** de corrente nem de tensão, por causa do diodo D900.
- **O GND novo do Top está todo solto** (44 ilhas), por causa de uma regra de conexão.

O roteamento está sólido: esquemático e PCB são iguais, não há curto nem folga abaixo de 4 mil, e os planos de alimentação estão contínuos.

## Decisões e andamento (2026-12-23, após a leitura do dono)

| Item | Decisão do dono | Situação |
|---|---|---|
| 1. VCCINT a 1,00 V | Intencional, reafirmado pelo dono: a placa parte em 1,00 V para o ensaio de envelhecimento | **Fechado, risco aceito.** Fica o registro: acima do máximo absoluto de 0,98 V de VCCBRAM/VCCINT_IO (DS930). R109 permanece em 31,6k |
| 2. SDA/SCL do CSKB | Corrigir | **Aplicado e salvo em 2026-12-23, 17:01.** Folha 09: labels trocados em R906/NP902 (SDA) e R907/NP900 (SCL). PCB: rota refeita com 1 via nova em (1692,5; 2800). Verificado: 0 diferenças de netlist, 0 folgas abaixo de 4 mil, as duas nets contínuas. Backups `*.bak-antes-swap-i2c` |
| 3. Entrada de 5 V | Adicionar resistor NP entre os pinos 2 e 3 do D900 | **Aplicado (falta salvar o PCB).** NP907, 0805, entre NetD900_2 e 5V, com polígonos no Top. Em voo, montar 0 Ω 0805 de 2 A ou mais. **Com o NP907 montado, não ligar a USB com o CSKB conectado:** a USB alimentaria o 5 V do satélite pelo diodo interno do Q900. O R909 (0402, cerca de 1 A) continua em série |
| 4. VGS do Q901 | Aceito | Fechado. Falta comprar o SIA436DJ, que não está no pedido |
| 5. Queda no shunt | Aceito, consumo baixo | Fechado |
| 6. GND do Top | Conexão Direct e via stitching | **Feito e salvo em 2026-12-23, 17:33.** 591 vias de GND novas, nenhuma em pad SMD nem fora da folga. O GND principal do Top passou de 11 para 597 vias. As 30 ilhas soltas foram removidas depois, com *Remove Dead Copper* (**falta salvar o PCB**; versão anterior em `PCB1.PcbDoc.bak-antes-ilhas`): todo pedaço de GND tem via. DRC das 17:32: 0 curtos e 0 nets abertas. Os 4 avisos do J800 vinham da regra dos furos-guia, agora restrita ao GND. O filete de máscara de 0,26 mil é do desenho decorativo no Top, em (168; 3133) |
| 7. Folgas para a JLCPCB | Aplicar | **Aplicado e salvo em 2026-12-23, 17:33.** Planos: 8 mil nas vias e 12 mil nos pinos passantes. GND P048/P049: 6 mil. Furos-guia de J701/J800: 10 mil. Contorno do VCCBRAM_1V alargado na Int5. Verificado: todos os planos inteiros e 0 folgas abaixo de 4 mil. Continuam abaixo de 0,20 mm as 138 vias junto a trilhas. Versão anterior: `PCB1.PcbDoc.bak-antes-folgas-jlcpcb` |
| 5 V no J901.49 | Confirmado pelo dono | Fechado |

## 2. Achados

### Críticos

**1. VCCINT e VCCBRAM programadas em 1,00 V (confirmado)**
- **Local:** folha 01, R109 = 31,6 kΩ no pino VSEL (30) da U100. NP101 não é montado, portanto não há divisor.
- **Evidência:** no datasheet do TPS546A24A, 31,6 kΩ é o código 10 (tabela 7-18). Sem divisor, a saída é 0,50 V + 10 × 0,05 V = **1,00 V** (tabela 7-13).
- **Limites (DS930, tabelas 1 e 2):**

| Trilho | Recomendado | Máximo absoluto |
|---|---|---|
| VCCINT | 0,825 a 0,876 V | 1,000 V |
| VCCBRAM e VCCINT_IO | 0,825 a 0,876 V | **0,980 V** |

- **Consequência:** a FPGA pode ser danificada ao ligar. A própria folha 03 e a `VCC.xlsx` pedem 0,85 V.
- **Correção (BOM e esquemático):** R109 = **17,8 kΩ 1 %** (código 7 = 0,85 V). Esse valor não foi comprado. Ver também o achado 5. Convém renomear a net `VCCINT_1V`, que induz ao erro.
- **Na primeira energização:** medir a saída da U100 antes de montar a FPGA.

### Altos

**2. SDA e SCL trocados no conector CSKB (confirmado contra o Nascerr)**
- **Local:** folha 09. R906 liga CSKB_SCL ao J901.41 e R907 liga CSKB_SDA ao J901.43. As opções NP900 (SDA no 21) e NP902 (SCL no 23) também estão invertidas.
- **Evidência:** o Nascerr usa 41 = SDA, 43 = SCL, 21 = SCL e 23 = SDA. A documentação do Pumpkin MBM2, a do GAUSS ABACUS e a do ISIS iOBC trazem o mesmo para 41/43.
- **Consequência:** a placa não conversa com o barramento do satélite. Nenhuma opção de montagem resolve.
- **Correção (esquemático e PCB):** trocar as nets CSKB_SDA e CSKB_SCL do lado do conector.

**3. Entrada de 5 V no limite (corrente e componentes confirmados; consumo estimado)**
- **Local:** folha 09. Todo o 5 V passa por D900 (SDM40E20LC, 400 mA por diodo). Pelo CSKB, passa também por R909 (0 Ω 0402, cerca de 1 A).
- **Corrente:** só a FPGA pede cerca de 0,27 A em 5 V para ligar (DS930, tabelas 7 e 8). Com MCU, SRAMs e 3,3 V, a estimativa é de 0,35 a 0,5 A.
- **Tensão:** o diodo derruba cerca de 0,31 V a 0,1 A e 0,43 V a 0,5 A. Sobram 4,57 V a partir de 5,00 V, e 4,32 V a partir de uma USB de 4,75 V. A U100 liga entre 4,2 e 4,4 V (R101/R105) e a U200 precisa de até 4,48 V.
- **Consequência:** aquecimento do diodo e risco de a placa não ligar ou reiniciar, principalmente pela USB.
- **Correção (esquemático e PCB):** usar diodo ideal/ORing ou um Schottky de 2 A ou mais por entrada, e R909 maior (0805/1206) ou ligação direta.

**4. Q901: gate no limite absoluto e peça não comprada (confirmado)**
- **Local:** folha 09. R904 leva o gate do Q901 (SIA436DJ) a +5V_CSKB.
- **Evidência:** VGS máximo absoluto de ±5 V. Com 5 V nominais não há margem, e com 5,25 V o limite é ultrapassado.
- **Compra:** veio o SI2329DS, que é P-CH em SOT-23 e não serve nem no circuito nem no footprint. O Comment no esquemático ainda diz `IRF8010PBF`.
- **Correção:** N-CH com VGS de ±8 V ou mais, ou um divisor no gate.

**5. A regulação do VCCINT ignora a queda do shunt (confirmado)**
- **Local:** R103 (VOSNS) mede a net `1V`, antes de R300 e R301 (10 mΩ).
- **Consequência:** cada 1 A tira 10 mV da FPGA. A 0,85 V, a margem até 0,825 V é de 25 mV, ou seja, 2,5 A sem contar tolerância e ripple; na prática, cerca de 1,5 A.
- **Correção:** estimar a corrente no Power Design Manager. Se passar de ~1,5 A, medir depois do R300, ou programar 0,86 V (R109 = 38,3 kΩ e NP101 = 127 kΩ).

**6. Polígono de GND do Top flutuando (confirmado)**
- **Local:** `GND_L01_P048`, com 44 pedaços e 8,25 pol² no total. **Nenhum** toca um pad ou via de GND.
- **Causa:** a regra `PolygonConnect_2` está em *No Connect* para esse polígono. No Bottom, 5 dos 14 pedaços do `GND_L08_P049` também estão soltos.
- **Consequência:** cobre flutuante ao lado de FMC, SRAM, USB e nós chaveados, que acopla ruído.
- **Correção (PCB):** mudar a regra para *Direct* nas vias e *Relief* nos pads, ligar *Remove Dead Copper*, repour e colocar vias de costura. O polígono é posterior ao último DRC, então rode o DRC de novo.

**7. Folga entre furo e cobre abaixo do que a JLCPCB pede (confirmado)**
- **O que é:** nos planos internos, cada via de outra net atravessa um buraco no cobre. A regra `PlaneClearance` define a distância entre o furo e o plano: hoje, 5 mil (0,127 mm). A broca desvia e as camadas não se alinham com perfeição; com pouca folga, a parede metalizada do furo pode encostar no plano e criar um curto interno, que não tem conserto.
- **JLCPCB:**

| Distância | Mínimo da JLCPCB | Na placa |
|---|---|---|
| Furo de via a cobre interno | 0,20 mm | 0,127 mm nos planos |
| Furo de pino (conectores) a cobre interno | 0,30 mm | 0,127 mm nos planos |
| Furo de via a trilha | 0,20 mm | 0,177 mm em 138 vias |
| Furo sem metalização a cobre | 0,20 mm | 0,10 mm em J701 e J800 |

- **Correção (PCB):** `PlaneClearance` de 8 mil para vias e 12 mil para pads passantes. Simulei: todos os planos continuam inteiros, exceto o **VCCBRAM_1V na Int5**, que se divide em 3 partes sob a FPGA e precisa ser alargado. Para as vias junto a trilhas, a folga de 4 mil teria de ir a 5 mil; peça a análise da JLCPCB antes de refazer rotas.
- **Ressalva:** pelo que conheço do Altium, a regra conta a partir do furo; confirme no Gerber.

### Médios

| # | Local | Problema e evidência | Correção |
|---|---|---|---|
| 8 | Folha 04, U205 | CFG_FCS_B, CFG_D2 e CFG_D3 sem pull-up. O UG860 (tabela 28) pede 2,4k no FCS_B e 4,7k nos outros. O boot pela flash pode falhar. | **Aplicado (falta salvar o PCB):** R232 = 2,4k no FCS_B, R233 = 4,7k no D2, R234 = 4,7k no D3, para 1,8 V |
| 9 | R227, SRAMs | PUDC_B alto desliga os pull-ups da FPGA na configuração. SRAM_CS1, CS2, WE e OE ficam flutuando, com risco de escrita espúria nas SRAMs. | Montar NP202 com 1k e tirar R227, ou pôr pull-ups de 10k |
| 10 | Folha 10 | Amplificadores de diferença com resistores de 1 %. No pior caso, o erro equivale a cerca de 40 mA (1 V), 72 mA (1,8 V) e 132 mA (3,3 V), com escala de 1 V/A. Isso pesa numa placa que mede envelhecimento. | Resistores de 0,1 %, amplificador dedicado ou calibração por placa |
| 11 | R306.2 e R307.2 | O sense do lado de 1 V sai do meio do polígono, não do pad do shunt. A medida inclui queda no cobre. Os lados de 1,8 V e 3,3 V e todas as saídas têm trilha própria. | Trilha Kelvin até o pad |
| 12 | 1212 vias, 13,78/7,87 mil | Anel de 2,95 mil (0,075 mm). Há cerca de 980 vias em pads SMD, 331 só na FPGA. | Via de 0,35/0,20 mm atende à JLCPCB, e a via-in-pad preenchida e metalizada é o padrão dela em 6 camadas ou mais. Confirmar no pedido. O cobre interno padrão é 0,5 oz; o stackup usa 1 oz. |
| 13 | J701 e J800 | Os furos-guia sem metalização estão a 4–5 mil do GND novo. | **Aplicado** com o item 7: 10 mil |
| 14 | USB | Par de 4/4 mil, 1075/1074 mil, 2 vias por linha. Cruza divisões na Int1 (3.3V/5V) e na Int5. Não há proteção ESD no J800. | Ajustar para 90 Ω com o fabricante, evitar as divisões e pôr um array ESD |
| 15 | 5V_USB → 5V | Os capacitores do trilho de 5 V somam muito mais que os 10 µF que a USB permite no plugue. | Chave com partida suave; pode ser resolvida junto do item 3 |
| 16 | R700 e R702 | O Comment diz 560 Ω e o PN é de 10 kΩ. A montagem fica ambígua. | Definir o valor |
| 17 | BOM | As duas pastas estão desatualizadas e diferem entre si. Q900, C100–C103, C206, C208, C220, C232, C236, C242, C700 e C701 já mudaram no esquemático e não na BOM. | Gerar uma BOM nova e apagar as antigas |
| 18 | Montagem | Não há fiduciais, e só há 2 pontos de teste (TP700 e TP701), nenhum em trilho. | 3 fiduciais por lado montado e pontos em cada trilho, PGOOD e GND |

### Baixos

- **R225** (PROGRAM_B) é de 10k; o UG860 pede no máximo 4,7k.
- **C114** (AVIN da U100) é de 6,3 V; o datasheet pede 1,5 × a tensão, ou seja, 7,5 V ou mais.
- **CSKB_SDA e CSKB_SCL** não têm pull-up na placa. Confirme que o barramento do satélite fornece.
- **LEDs verdes** com 10k em 3,3 V recebem uma fração de mA e devem ficar fracos.
- **U202**: o esquemático pede REF3012 e a peça comprada é a REF3112. Atualize o PN.
- **DRC de 22/12**: 446 silk × silk, 46 silk × máscara, 25 furo × furo e 4 furos de fixação de 126 mil (intencionais). Dos 25 furo × furo, 23 são na mesma net; o menor tem 8,13 mil.
- **35 pares net/camada cruzam divisões de plano**, entre eles CFG_CCLK, JTAG, MCU_A8, A12, A18, D0 e D15. Para FMC e JTAG é aceitável; CFG_CCLK merece um capacitor de costura.
- **Trilhas duplicadas** em SRAM_A9 (3), AGND (6) e VCCADC (2).
- **ERC**: 51 mensagens, nenhuma com erro real. As de "no driving source" vêm de pinos passivos. U801.18 a 20 estão soltos, sem marcador No ERC.
- **PrjPcb** repete arquivos `.Harness` na lista. `10 - VCCINT Step-Down.SchDoc` e os `.Harness` antigos não são usados e podem sair.

## 3. Árvore de alimentação

Correntes estimadas; o consumo da FPGA precisa do Power Design Manager.

| Trilho | Origem | Valor calculado | Corrente estimada | Limite | Situação |
|---|---|---|---|---|---|
| 5V | USB ou CSKB, via D900 | 4,3 a 4,7 V | 0,35 a 0,5 A | 0,4 A | **Sem margem** (3) |
| 1V → VCCINT/VCCBRAM | U100 | **1,00 V** | 0,8 A ao ligar | 10 A; shunt cerca de 1,5 A | **Errado** (1, 5) |
| 1.8V / 1.8V_FPGA | U200 SW1 | 1,80 V | 0,3 a 0,5 A | 4 A | OK |
| 3.3V_FPGA / VCCO68 | U200 SW2 | 3,30 V | < 0,2 A | 4 A | OK |
| 3.3V | U200 SW3 | 3,30 V | < 0,1 A | 2 A | OK |
| VCC_MCU | U200 SW4 | 3,30 V | 0,1 a 0,2 A | 2 A | OK |
| FT232 | 5V_USB direto | 3,3 V interno | não estimada | não verificado | OK, só com USB |

- **Sequência correta:** VCCINT → PGOOD → 1,8 V → 3.3V_FPGA, como o DS930 recomenda. As rampas ficam em cerca de 3 ms (U100) e 14 ms (U200), dentro de 0,2 a 40 ms.
- **PC6 em nível baixo** desliga FPGA e SRAMs. O firmware precisa deixar a FMC em alta impedância enquanto a FPGA estiver sem alimentação.
- **Compensação da U200:** o 1.8V_FPGA tem muito mais capacitância que os 2 × 22 µF locais. Minha estimativa é estável, mas meça a resposta a degrau em bancada.

## 4. Pendências antigas

| Item | Estado |
|---|---|
| D900 e R909 em série com o 5 V | **Aberta** (3) |
| R306.2 e R307.2 no polígono de 1 V | **Aberta** (11) |
| U901/U902 da UART | **Não se aplica mais.** J900 vai direto a AD2/AE2 (banco 66, 3,3 V) por R908 e R911 de 100 Ω |
| Pull-ups de configuração e R225 | **Aberta** (8) |
| PUDC_B e seleção das SRAMs | **Aberta** (9) |
| Q900 | **Resolvida no projeto**: SIA477EDJT com footprint SC70-6. Falta conferir o footprint com o desenho |
| Q901 | **Aberta** (4) |
| C100–C103, C208, C220, C232, C242, C206 | **Resolvida** no esquemático e no PCB; a BOM não acompanhou |
| C236, C700, C701 | **Resolvida**: 5,6 pF 0402, comprado |
| C114 | **Aberta**, baixa |
| C267 e C277 a 3,3 V | **Aberta**, baixa: perdem capacitância, mas há outros capacitores no trilho |
| Curto EECS/EECLK/EEDATA | **Resolvida**: 0 violações na checagem geométrica |
| Trilhas duplicadas em SRAM_A9 | **Aberta**, sem efeito elétrico |
| SRAM_WE × SRAM_D11 | **Não reavaliada**; antes classificada como opcional |
| `pinagem_fpga_io.txt` | **Parcial**: os pinos do MCU estão certos, mas FPGA_RX/TX ainda aparecem em C9/B9 |
| `VCC.xlsx` | **Aberta**: Vcco_66 e Vcco_67 ainda em 1,8 V; o correto é 3,3 V |

A conclusão de que MCU e SRAM não precisam de equalização continua válida.

## 5. Cobertura

**Verificado**
- **Netlist:** compilador do Altium × PCB, 345 componentes e todos os pinos: nenhuma diferença. Usei o meu leitor das folhas para nomes, valores e PNs, mas não refiz a netlist inteira por ele.
- **Geometria:** folga entre todos os objetos, furos, conectividade com os quatro planos, colisão de corpos 3D no mesmo lado e distância à borda.
- **Mecânica:** furos e conectores CSKB na mesma posição relativa do Nascerr e do FPGAging.

| CI | O que foi conferido |
|---|---|
| U100, U200 | Pinos, straps, tensões, enables e sequência contra o datasheet |
| U201 | Alimentação, bancos, configuração, clock e SYSMON contra o pacote de pinos, DS930 e UG860 |
| U700 | FMC, OCTOSPI1, SWD, BOOT0, NRST e alimentação, pelos nomes do símbolo e por conhecimento da família; **sem abrir o datasheet** |
| U900 | Limites elétricos no datasheet; pinos por conhecimento da peça |
| B600, B601 | Sinais e alimentação pelo símbolo. As esferas A6 e E3, sem conexão, **não foram confirmadas** |
| B602, U205, U206, U800, U801, U202, U203, U204, U300–U303, U802–U805 | Ligações e direção por conhecimento da peça; **sem abrir o datasheet** nesta revisão |

**Não verificado**
- **Medidas dos footprints:** conferidas depois, ver seção 5b.
- Desacoplamento da FPGA contra a UG583: não achei a tabela do XCSU35P na cópia local.
- Consumo real da FPGA, simulação térmica, queda DC detalhada e resposta das fontes.
- Pinagem do D900 e do Q900: conferida depois, ver seção 5b.
- Gerbers, que ainda não existem. Confira neles as antipads e o GND do Top.

## 5b. Footprints × desenhos dos fabricantes (2026-12-23)

Medidas em mm, lidas do PCB e comparadas com o desenho do fabricante. Nenhum erro **no cobre**; na pasta de solda havia erros, ver abaixo.

| Peça | O que foi conferido | Resultado |
|---|---|---|
| Q900 (SiA477EDJT), Q901 (SiA436DJ) | Pads, dreno, fonte e pinos 1–7 (Vishay 73001 e 70486) | OK; pad de fonte deslocado 0,04, sem efeito |
| D900 (SDM40E20LC) | Pads e polaridade: anodos embaixo, catodo comum no pino 3 (DS30298) | OK |
| U206 (DSC1123, no Bottom) | Passo de 0,825, pads e sentido dos pinos (C04-1005A) | OK |
| L100 (IHLP-2020BZ) | Vão 2,80 e total 6,76 (pedido: 2,95 e 6,76) | OK |
| L200–L203 (SRP4020TA) | Vão 2,2, total 5,2, altura 2,4 | OK, exato |
| J800 (USB4105) | Pads, ordem dos contatos, rasgos 0,6 × 1,7 e 0,6 × 1,4, furos-guia | OK. A borda do conector fica 0,13 para dentro da borda da placa |
| J701 (FTSH-107) | Passo, numeração e pinos-guia a 6,35 | OK |
| X700 (NX3225GA), X701 (NX3215SA), Y800 (ABM8) | Pads e pinos | OK; X700 e X701 com pads cerca de 0,1 menores que o recomendado, cobrindo os terminais |
| U100, U200, U900, U203, U204, U802–U805 | Padrões RVF0040A, RGZ0048B, DGK0008A e DBV0006A da TI | OK |
| B602 (W25Q128, WSON 8 × 6) | Passo, pads e pad central 3,4 × 4,3 | OK |
| U700 (UFBGA144) | Passo de 0,8, 10 × 10, posição da esfera A1 | OK; pad de 0,356, a ST recomenda 0,40 |
| U201 (SBVB625) | 625 esferas, passo de 0,8, posição da A1 | OK; pad de 0,45 não comparado com recomendação da AMD |
| SW200, SW700, SW701 (SKRPADE010) | Pads e pares ligados internamente | OK. A numeração difere da Alps, mas cada par interno está numa net só |

**Pasta de solda (erros apontados pelo dono e auditoria de todos os pads, 2026-12-23).** Figura: `PASTA_DE_SOLDA.png`. Aplicado no PCB e na `PcbLib`, **falta salvar os dois**:

| Footprint | Erro | Correção |
|---|---|---|
| SC70-6L_VIS (Q900, Q901) | Pinos 1 a 6 sem abertura; 3 e 4 ficavam sem pasta nenhuma | Abertura igual ao pad |
| QFN50P700X700X100-49N-D (U200) | Pad térmico com abertura única de 4,2 × 4,2 (100 %) | 9 aberturas de 1,17 com passo de 1,37 (70 %), como no RGZ0048B da TI |
| VDFN6_2.5X2_MCH (U206) | Pinos 1, 3, 4 e 6 sem pasta | Abertura igual ao pad |

U900 (DGK0008A_L): a abertura cobria 47 % do pad; passou a 100 % no PCB e na biblioteca. Aberto: TP700/TP701: o footprint é um pad SMD sem furo, mas o PN 5001 (Keystone) é, pelo que conheço, um ponto de teste de furo passante.

**Sem desenho do fabricante nesta conferência** (o site não abriu): U801 (FT232H), U205 (MT25Q), U800 (93LC56B), U300–U303 (AD8628), U202 (REF31xx), B600/B601 (SRAM), J901/J902 (ESQ-126), LEDs e J700/J900. As medidas são coerentes com os encapsulamentos padrão. Pontos a confirmar: esferas A6 e E3 da SRAM e polaridade dos LEDs na serigrafia. J700: o dono confirmou que o display usa GND, 3V3, SCL, SDA, igual ao PCB.

## 6. Perguntas

1. O 5 V do satélite vem mesmo pelo J901.49? Em várias placas CubeSat ele está no segundo conector, pinos 25 e 26, que aqui estão sem conexão.
2. Quem fabrica a placa? **Respondido: JLCPCB.**
3. Qual é o consumo esperado do experimento na FPGA? Ele define os itens 3 e 5.

## Fontes externas

- [TPS546A24A, tabela de resistores](https://ti.com/document-viewer/ja-jp/TPS546A24A/datasheet/GUID-969B950C-3B8C-435E-B484-2A570878D393)
- [TPS65400](https://www.ti.com/document-viewer/TPS65400/datasheet) e [TCA9511A](https://www.ti.com/document-viewer/TCA9511A/datasheet)
- [SiA436DJ](https://www.vishay.com/docs/63535/sia436dj.pdf) e [SDM40E20LC na DigiKey](https://www.digikey.ca/en/products/detail/diodes-incorporated/SDM40E20LC-7/1935430), consultados pelo resumo da busca; a queda do D900 vem do [manual da família](https://www.manualsdir.com/manuals/305220/diodes-sdm40e20l-_s-_c-_a.html)
- [Capacidades da JLCPCB](https://jlcpcb.com/capabilities/pcb-capabilities)
- I2C no CSKB: [Pumpkin MBM2](https://kubos-preservation-group.github.io/kubos/obc-docs/mbm2/working-with-the-mbm2.html), [ISIS iOBC](https://www.isispace.nl/wp-content/uploads/2016/02/ISIS-IOBC-OS-0001-OBC_Option_Sheet-03_01.pdf) e [GAUSS ABACUS](https://www.gaussteam.com/wordpress/wp-content/uploads/2017/11/Datasheet_OBC_ABACUS_2017.pdf)
