# Prompt — Revisão geral do FPGAging_Lite (esquemático e layout)

> Antes de colar: no Altium, salve tudo (File » Save All) e deixe o projeto aberto.
> Cole o texto a partir de "Tarefa" numa sessão nova do Claude Code aberta em `C:\Repositorio_Remoto\FPGAging_Lite`.
> Escrito em 2026-12-23, com base no `PCB1.PcbDoc` e no DRC de 2026-12-22 11:53.

---

## Tarefa

Faça a revisão final do projeto FPGAging_Lite antes da fabricação. Procure erros no esquemático, no layout e na correspondência entre os dois, e me diga se a placa pode ser fabricada.

O que mais me interessa são os erros que inutilizam a placa ou obrigam a refazê-la: alimentação errada, pino trocado, footprint que não corresponde à peça, sinal sem conexão, componente fora do limite, sequência de energização inválida. Problemas de serigrafia e de organização entram no relatório, mas não podem tomar o lugar desses.

A placa tem uma FPGA U201 (XCSU35P, SBVB625), um MCU U700 (STM32L4R9ZIJ6), duas SRAMs B600/B601 (IS61WV204816ALL), a flash B602 no MCU, a flash de configuração U205, as fontes U100 (TPS546A24A) e U200 (TPS65400), o USB-JTAG U801 (FT232H), a medição de corrente e os conectores CSKB J901/J902. São 8 camadas: Top, Int1 PWR, Int2 GND, Int3 e Int4 sinal, Int5 PWR, Int6 GND e Bottom.

## Limites

- **Esta tarefa é só de leitura.** Não altere, não salve e não rode ECO em nenhum arquivo do projeto. Trabalhe em cópias no scratchpad. No Altium aberto, rode apenas scripts que leem (dump, compilação, ERC). A única escrita no repositório é o relatório.
- Não corrija nada. Descreva a correção e espere minha decisão.
- Pode baixar datasheets, erratas e guias dos sites dos fabricantes para o scratchpad.
- Os projetos de referência (`C:\Users\Public\Documents\Altium\FPGAging` e outros) também são só de leitura.

## Fontes e confiança

1. O estado real são os `.SchDoc` listados no `FPGAging_Lite.PrjPcb` e o `02 - PCB\PCB1.PcbDoc`. Confira se o que está aberto no Altium é igual ao que está no disco. Se houver alteração não salva, me avise antes de continuar.
2. Para os limites elétricos e a pinagem, valem os datasheets. `00 - DOCUMENTS/FPGA` e `00 - DOCUMENTS/Fonte` têm os da FPGA e os de fonte. Os demais precisam ser obtidos.
3. As notas em `.claude/memory/` e os `.md` em `00 - DOCUMENTS/` explicam as decisões, mas várias partes estão desatualizadas. Uma afirmação de "conferido" ou "aplicado" nesses textos **não serve como prova**: confira de novo no arquivo.

Leia `.claude/memory/altium-script-placement.md` antes de usar scripts. Se as ferramentas citadas não existirem nesta máquina, reescreva o que precisar. Extraia a netlist do esquemático e a do PCB por caminhos independentes e compare as duas.

## O que revisar

Use as listas como cobertura mínima. Se encontrar outro risco, siga-o.

### 1. Esquemático

- **ERC**: compile o projeto e classifique cada mensagem. Verifique também o que a matriz de ERC e os marcadores No ERC escondem.
- **Conexões**: nets com um só pino, nets com nomes parecidos, portas e harness sem par entre folhas, pinos soltos que não podem ficar soltos, nets unidas ou separadas por engano. O projeto tem arquivos `.Harness` antigos fora do projeto e a folha `10 - VCCINT Step-Down.SchDoc` não faz parte dele: confirme que nada depende deles.
- **Todos os CIs, pino a pino, contra o datasheet**: número e função do pino, alimentação, enable, reset, straps, endereço I2C, pinos não usados e exposed pad. Compare também o símbolo com o footprint.
- **Fontes**: recalcule tensão de saída, corrente limite, frequência, compensação, soft-start, indutor e capacitores de entrada e saída, com a perda por DC bias. Monte a árvore de alimentação com a corrente estimada e a margem de cada trilho e de cada elemento em série (diodo, MOSFET, shunt, resistor 0R, ferrite, conector). Verifique o caso de alimentação só pelo USB, só pelo CSKB e pelos dois juntos.
- **Sequência e inicialização**: ordem de subida e descida exigida pelo DS930 e pelo datasheet do MCU, dependências entre os enables, power-good, e corrente entrando pelos I/Os de um chip ainda desligado.
- **FPGA**: VCCO de cada banco contra o nível do que está ligado nele, pinos de configuração, modo de boot, PUDC_B, pull-ups, JTAG, XADC/SYSMON, clock em pino adequado e desacoplamento por trilho contra o UG583.
- **MCU**: BOOT0, NRST, VDDA/VREF, VCAP ou SMPS, cristais e capacitores de carga, função alternativa de cada pino usado (FMC, OCTOSPI1, I2C1/2/3, USART2, ADC), SWD.
- **Interfaces entre tensões**: VIH/VIL/VOH/VOL e tensão máxima em cada ligação, direção e alimentação dos tradutores de nível, pull-up em cada barramento I2C e em cada chip select.
- **Medição de corrente**: ganho, faixa, polaridade, queda no shunt e faixa de entrada do ADC.
- **Conectores**: pinagem do CSKB contra a norma e contra o uso previsto, USB-C (CC, ESD, VBUS), JTAG, UART e OLED.

### 2. Esquemático × PCB × BOM

- Diferença de componentes, nets, footprints e valores entre esquemático e PCB: deve ser zero.
- Footprint de cada CI, MOSFET, diodo, conector, cristal e indutor contra o desenho mecânico **da peça que será montada**: medidas dos pads, pino 1, espelhamento das peças no Bottom, furos.
- BOM contra `08 - ORDERS/Comparativo_BOM_x_Pedido.md` e a planilha do pedido. O que foi comprado encaixa e funciona no circuito atual? O projeto tem duas pastas de BOM (`05 - BOM` e `05-BOM`): diga qual é a válida, se alguma for.

### 3. Layout

- **DRC**: o último resultado tem 0 curtos e 0 nets abertas, com 521 violações (446 silk × silk, 46 silk × máscara, 25 furo × furo, 4 tamanho de furo). Classifique cada grupo. Isso **não encerra a verificação**, porque as regras são permissivas: furo mínimo de 1 mil, filete de máscara de 1 mil, e o relatório não traz resultado de component clearance, plane clearance nem par diferencial. Verifique por geometria o que as regras não cobrem.
- **Conectividade real**: GND e cada trilho até cada pino, incluindo os planos negativos Int1 e Int5. Procure ilhas, regiões com net errada, gargalos entre antipads (principalmente sob a BGA) e vias que atravessam a região errada.
- **Corrente**: largura, quantidade de vias e queda de tensão entre a fonte e a carga, em especial VCCINT, 1,8 V, 3,3 V e a entrada de 5 V. Considere o alívio térmico configurado nas vias de plano e o furo de 7,9 mil.
- **Fontes chaveadas**: laço de entrada, nó SW, retorno, separação AGND/PGND, ponto de medida do feedback e do sense remoto, vias térmicas.
- **Desacoplamento**: distância e indutância até o pino, e se cada pino crítico tem capacitor.
- **Sinais**: plano de referência contínuo sob cada net rápida, travessia de divisões em Int1/Int5, retorno nas trocas de camada, par USB (impedância, simetria), par LVDS do clock, FMC, SRAM, OCTOSPI, SPI de configuração, cristais, e sinais analógicos perto de SW ou de barramentos.
- **Medição dos shunts**: ligação Kelvin de cada canal, dos dois lados.
- **Fabricação**: anel anular, relação espessura/furo, via-in-pad (exige preenchimento e cobertura metálica?), furo a furo, cobre até a borda, máscara e pasta, vias abertas em pads, stackup simétrico e completo. Diga quais capacidades o fabricante precisa ter e o que encarece.
- **Montagem e mecânica**: contorno e furos contra o padrão PC/104 do CubeSat, altura e colisão entre peças, conectores acessíveis, polaridade e pino 1 visíveis, fiduciais, pontos de teste nos trilhos e sinais necessários para ligar a placa pela primeira vez.

### 4. Pendências já registradas

Verifique o estado atual de cada uma e diga se está **resolvida**, **aberta** ou **não se aplica mais**:

| Item | Onde foi registrado |
|---|---|
| D900 (400 mA por diodo) e R909 (0R 0402, ~1 A) em série com todo o 5 V da placa | nota `planos-power-int1-int5` |
| R306.2/R307.2 (sense) ligados dentro do polígono de 1 V | nota `planos-power-int1-int5` |
| UART da FPGA: os tradutores U901/U902 tinham VCCB e DIR errados. Hoje eles não existem mais no esquemático nem no PCB: confira como J900 e os pinos C9/B9 da U201 ficaram ligados | `PROPOSTA_OSCILADOR_E_PINOS.md`, 3.2 |
| CFG_FCS_B, CFG_D2 e CFG_D3 sem pull-up; R225 de 10k no PROGRAM_B | idem, 3.3 |
| PUDC_B alto sem pull-up em SRAM_CS1/CS2/WE/OE | idem, 3.4 |
| Q901: comprado P-CH no lugar de N-CH; Q900 com encapsulamento e pinagem diferentes | `Comparativo_BOM_x_Pedido.md` |
| C100–C103, C208, C220, C232, C242 e C206 com tamanho diferente do comprado; C236, C700/C701 e C114 | idem |
| C267 e C277 de 6,3 V trabalhando a 3,3 V | `FLASH_NO_MCU_3V3.md` |
| Curto EECS/EECLK no Int3 e EEDATA a 1,15 mil das vias sob U801 (o último DRC não acusa) | nota `i2c-separado-roteamento-final` |
| Trilhas duplicadas em SRAM_A9; SRAM_WE × SRAM_D11 empilhadas | `ANALISE_BARRAMENTO_SRAM_FPGA.md` |
| `pinagem_fpga_io.txt` e `VCC.xlsx` desatualizados | `ANALISE_BARRAMENTO_MCU_FPGA.md` e `FLASH_NO_MCU_3V3.md` |

Não refaça a análise de equalização dos barramentos MCU e SRAM: já foi concluído que não é necessária. Só verifique se alguma premissa dela mudou, porque os planos Int1/Int5 ganharam nets e divisões depois.

## Critério para um achado

- Cada achado precisa de **evidência**: folha, designador, pino e net, ou camada e coordenada em mil relativa à origem da placa; mais o valor medido ou calculado e o limite, com documento, página ou tabela.
- Antes de registrar um achado crítico ou alto, tente derrubá-lo: volte ao arquivo, releia a nota de rodapé do datasheet e veja se há intenção de projeto que o explique.
- Separe **confirmado** de **suspeita**. Numa suspeita, diga o que falta para confirmar.
- Se não conseguiu verificar algo (datasheet inacessível, dado ausente), declare. Não conclua que está certo.

Gravidade:
- **Crítica**: a placa não funciona, danifica peça ou não pode ser fabricada/montada.
- **Alta**: função importante falha, ou opera fora do limite em alguma condição.
- **Média**: margem ruim, risco de confiabilidade ou retrabalho possível à mão.
- **Baixa**: documentação, serigrafia e limpeza.

## Execução

Comece pela extração dos dados e pela comparação esquemático × PCB, porque o resto depende delas. Depois, pode usar até 4 subagentes em paralelo, só de leitura: alimentação; FPGA e configuração; MCU, memórias e interfaces; layout e fabricação. Entregue a eles os dados já extraídos. Confira você mesmo, no arquivo, todo achado crítico ou alto que vier deles.

Não pare para pedir aprovação entre as fases. Só pergunte se faltar algo que apenas eu sei e que mude o resultado. Dúvidas menores vão para o relatório.

## Entrega

Crie `00 - DOCUMENTS/RELATORIO_REVISAO_GERAL.md`, em português, nesta ordem:

1. **Parecer**: pode fabricar, pode fabricar após correções, ou não pode; com os motivos em poucas linhas.
2. **Achados**, do mais grave para o mais leve: número, gravidade, confirmado ou suspeita, local, problema, consequência, evidência e correção proposta. Diga se a correção muda o esquemático, o PCB, a BOM ou só o firmware/XDC. Agrupe os repetitivos, como os de serigrafia.
3. **Árvore de alimentação** com corrente estimada, limite e margem por trilho.
4. **Pendências antigas**: tabela com o estado atual.
5. **Cobertura**: o que foi verificado e como, e o que não foi verificado e por quê. Inclua uma linha por CI.
6. **Perguntas para mim**, se houver.

No chat, responda só com o parecer, os achados críticos e altos e o link do relatório.
