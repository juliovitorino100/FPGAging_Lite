# Prompt — Roteamento FPGA ↔ MCU (harness "MCU")

> Cole o texto abaixo (a partir de "Tarefa") numa sessão nova do Claude Code aberta em `C:\repositorio_remoto\FPGAging_Lite`.
> Dados extraídos do dump do Altium aberto em 2026-12-04 16:47, já com o roteamento SRAM aplicado. Coordenadas em mil, relativas à origem da placa, como o `dump.pas` grava.

---

## Tarefa

Rotear no `02 - PCB\PCB1.PcbDoc` (aberto no Altium) **as 43 nets do harness `MCU`** (folhas `04 - FPGA_IO_MCU` e `07 - MCU`) entre a FPGA **U201** (XCSU35P, BGA625, passo 0,8 mm) e o microcontrolador **U700** (STM32L4R9ZIJ6, UFBGA144 10×10 mm, passo 0,8 mm). É o barramento FMC assíncrono: `MCU_A[20..0]`, `MCU_D[15..0]`, `MCU_CS`, `MCU_OE`, `MCU_WE`, `MCU_UB`, `MCU_LB` e `MCU_WAIT`. Não mexer em nenhuma outra net, plano, componente, polígono ou regra.

**Pode trocar os pinos do lado da FPGA. Os do lado da MCU, não.** As esferas da U700 são as funções FMC fixas do STM32. Hoje os sinais estão nos bancos 65 (endereços e controle) e 66 (dados). O banco 65 fica atrás do 66 e não encosta na borda da MCU. Os bancos **66 e 67** formam a fileira de bordo voltada para a U700, que está centrada em x 750, entre os dois. Escolher as esferas da FPGA nos bancos 66/67 para facilitar o roteamento, do mesmo jeito que foi feito no harness SRAM (ver `00 - DOCUMENTS/PINAGEM_SRAM_PROPOSTA.md`).

O trabalho tem **duas etapas, nesta ordem**. Entre elas, parar e esperar a aprovação do usuário:

### Etapa 1 — Proposta de pinagem e prévia (sem mexer no Altium)
- Escolher para cada net uma esfera de I/O livre nos bancos 66/67. São 42 I/O em cada banco: no 66, 16 estão com `MCU_D*` e 26 estão livres; no 67, todas as 42 estão livres. **Deixar livres os pinos GC/HDGC (clock capable) e VRP.** As esferas que forem desocupadas no banco 65 ficam livres.
- Objetivo, em ordem de prioridade:
  1. **0 vias novas**: cada net numa única camada, de uma via-in-pad à outra;
  2. a ordem das saídas na FPGA segue a ordem das esferas na U700, sem cruzamentos dentro da mesma camada;
  3. comprimentos curtos e parecidos.
- Usar **Top, Int3, Int4 e Bottom**.
- Entregar ao usuário:
  - `00 - DOCUMENTS/PINAGEM_MCU_PROPOSTA.md`: tabela com net, esfera e banco atuais, esfera e banco novos, nome do pino (do `xcsu35psbvb625pkg.csv`), esfera da U700, camada, vias novas e comprimento;
  - `PINAGEM_MCU_PROPOSTA.png`: prévia por camada;
  - o resultado da checagem de folga.
- **Parar** e esperar a aprovação.

### Etapa 2 — Aplicar (só depois da aprovação)
1. Fazer os backups: `01 - SCHEMATICS\04 - FPGA_IO_MCU.SchDoc.bak-antes-pinswap-mcu` e `02 - PCB\PCB1.PcbDoc.bak-antes-roteamento-mcu`.
2. **Esquemático, folha 04**: mover os net labels e fios dos 43 sinais para os pinos novos da U201, no mesmo padrão de desenho. Atualizar as NOTES da folha se citarem bancos. Conferir lendo o documento de volta. Não salvar.
3. **PCB**: não depender do usuário rodar o Update PCB. No SRAM, ele não sabia desse passo. Pelo script:
   - trocar as nets dos pads da U201: as esferas antigas ficam sem net e as novas recebem a net;
   - remover as via-in-pads das esferas antigas;
   - colocar via-in-pad 13,8/7,9 mil (Top–Bottom) nas esferas novas. As esferas livres dos bancos 66/67 hoje **não têm via**;
   - criar as trilhas.

   Rodar primeiro com **uma net de teste**, conferir com dump e só depois aplicar o resto. Sem salvar.
4. Verificar com um novo dump: as nets dos pads, as vias, a conectividade e a folga. Depois pedir ao usuário para rodar o **DRC**. Explicar o caminho exato do menu (Tools » Design Rule Check » Run Design Rule Check), porque o usuário não conhece todos os comandos.
5. Atualizar `00 - DOCUMENTS/FPGA/pinagem_fpga_io.txt`: só as linhas `MCU_*`, mantendo o formato e o CRLF.
6. Lembrar o usuário de salvar **a folha 04 e o PCB1 juntos**.

## Contexto físico

**Posições** (centro, mil, origem da placa):
- **U201** em (750,7; 1234,5), Top, rot 270.
  - As letras das esferas variam em X: A em x 1128,7 e AE em x 372,8, com passo de 31,5.
  - Os números variam em Y: 1 em y 1612,5 e 25 em y 856,6.
  - A **coluna 1 (y 1612)** é a borda voltada para a MCU.
- **U700** em (749,6; 2244,3), Top, rot 270.
  - As letras variam em X: A em x 922,8 e M em x 576,4, com passo de 31,5.
  - Os números variam em Y: 1 em y 2417,5 e 12 em y 2071,0.
  - A **coluna 12 (y 2071)** é a borda voltada para a FPGA.
- O corredor entre a U201 (y 1612) e a U700 (y 2071) tem ~**458 mil**.

**Bancos da U201 perto da MCU** (VCCO de todos = `1.8V_FPGA`):

| Banco | Tipo | Faixa X | Faixa Y | Situação |
|---|---|---|---|---|
| 66 | HD | 373 – 751 | 1424 – 1612 (bordo) | 16 com MCU_D*, 26 livres |
| 67 | HD | 751 – 1129 | 1424 – 1612 (bordo) | 42 livres |
| 65 | HD | 373 – 625 | 1266 – 1549 (atrás do 66) | 27 com MCU_A*/controle, 15 livres |
| 68 | HD | 877 – 1129 | 1329 – 1549 | FLASH/UART (3,3 V): **não usar** |

**Via-in-pad**: todas as esferas MCU atuais da U201 e todas as 85 esferas com net da U700 têm via passante de 13,8/7,9 mil. Cada net, portanto, já está disponível em todas as camadas na ponta da MCU. Os pads da U700 têm 14 mil.

**Stackup** (novo, definido pelo usuário em 2026-12-04):

| # | Camada | Uso |
|---|---|---|
| 1 | Top | sinal |
| 2 | Int1 | plano PWR: **não rotear** |
| 3 | Int2 | plano GND: **não rotear** |
| 4 | Int3 (MidLayer2, id 3) | sinal |
| 5 | Int4 (MidLayer3, id 4) | sinal |
| 6 | Int5 | plano PWR: **não rotear** |
| 7 | Int6 | plano GND: **não rotear** |
| 8 | Bottom (id 32) | sinal |

Int3 e Int4 são adjacentes: **não empilhar trilhas paralelas** uma sobre a outra. Lado a lado com deslocamento horizontal ≥ 10 mil é aceito.

**Regras ativas**: Clearance 4 mil; Width 4–20 mil; vias com mínimo de 13,8/7,9; Hole-to-hole 10 mil.
- Trilha de **4 mil** dentro dos BGAs. Cabe 1 trilha por canal entre vias-in-pad.
- Fora dos BGAs, trilhas de 4–5 mil.
- Cantos a 45°, sem ângulos agudos e sem stubs.

**Obstáculos conhecidos**:
- **Top, corredor**: C711 (613, 1939), C717 (739, 1939), C716 (802, 1939), C715 (865, 1939) e TP701 (1175, 1945).
- **Top, perto da U700**: C718/C719/C720 (x 452, y 2091–2381), C705–C710 e R704–R706 (y ~2542, abaixo da MCU).
- **Bottom sob a U201, perto da borda da MCU**: desacoplamento C264–C269, C274, C277–C279 e C286–C288 (x 405–1081, y 1359–1580).
- **Bottom**: nenhum componente no corredor nem sob a U700.
- Não há vias nem trilhas de cobre no corredor hoje. Ler tudo no dump antes de planejar.
- O roteamento SRAM (61 nets) fica do outro lado da U201 (colunas 17–25, y < 1100). Não mexer nele.

**Requisitos elétricos**: barramento FMC assíncrono, trechos curtos (< 1 pol). Não há casamento rígido de comprimento: **sem serpentinas**. Reportar o comprimento de cada net e sinalizar qualquer diferença > 500 mil dentro de um grupo (endereços, dados).

**Pontos a confirmar com o usuário (não corrigir sozinho)**:
- **`MCU_WAIT` não tem pad na U700**: só existe na U201 (AB8). Perguntar se deve ir ao FMC_NWAIT do STM32 (corrigir o esquemático da folha 07) ou se fica sem rotear. Não inventar a ligação.
- **Tensão de `VCC_MCU`**: os bancos 65/66/67 são 1,8 V. As nets MCU ligam a U201 direto à U700, sem tradutor, então `VCC_MCU` precisa ser 1,8 V. Confirmar no esquemático (folha 02) e avisar se não for.

## Tabela de nets (43): situação atual

| Net | U201 esfera (banco) | Pino atual | U201 (x, y) | U700 esfera (x, y) |
|---|---|---|---|---|
| MCU_A0 | AB9 (65) | IO_L1N_65 | (467, 1361) | E3 (797, 2354) |
| MCU_A1 | AA9 (65) | IO_L1P_65 | (499, 1361) | E2 (797, 2386) |
| MCU_A2 | AE9 (65) | IO_L2N_65 | (373, 1361) | E1 (797, 2417) |
| MCU_A3 | AE10 (65) | IO_L2P_65 | (373, 1329) | E5 (797, 2291) |
| MCU_A4 | AD6 (65) | IO_L3N_65 | (404, 1455) | F3 (765, 2354) |
| MCU_A5 | AD7 (65) | IO_L3P_65 | (404, 1424) | F4 (765, 2323) |
| MCU_A6 | AE5 (65) | IO_L4N_65 | (373, 1486) | G5 (734, 2291) |
| MCU_A7 | AE6 (65) | IO_L4P_65 | (373, 1455) | J6 (671, 2260) |
| MCU_A8 | AE7 (65) | IO_L5N_65 | (373, 1424) | M7 (576, 2229) |
| MCU_A9 | AE8 (65) | IO_L5P_65 | (373, 1392) | H6 (702, 2260) |
| MCU_A10 | Y9 (65) | IO_L8N_D30_65 | (530, 1361) | L7 (608, 2229) |
| MCU_A11 | W9 (65) | IO_L8P_D31_65 | (562, 1361) | M8 (576, 2197) |
| MCU_A12 | AC7 (65) | IO_L9N_D26_65 | (436, 1424) | F12 (765, 2071) |
| MCU_A13 | AB7 (65) | IO_L9P_D28_65 | (467, 1424) | F7 (765, 2229) |
| MCU_A14 | Y6 (65) | IO_L10N_D22_65 | (530, 1455) | F10 (765, 2134) |
| MCU_A15 | W6 (65) | IO_L10P_D24_65 | (562, 1455) | F8 (765, 2197) |
| MCU_A16 | AC6 (65) | IO_L11N_D20_65 | (436, 1455) | G11 (734, 2103) |
| MCU_A17 | AB6 (65) | IO_L11P_65 | (467, 1455) | G9 (734, 2166) |
| MCU_A18 | AB4 (65) | IO_L12N_D16_65 | (467, 1518) | G10 (734, 2134) |
| MCU_A19 | AB5 (65) | IO_L12P_D18_65 | (467, 1486) | B3 (891, 2354) |
| MCU_A20 | AD4 (65) | IO_L13N_65 | (404, 1518) | D3 (828, 2354) |
| MCU_D0 | U5 (66) | IO_L24N_66 | (625, 1486) | G8 (734, 2197) |
| MCU_D1 | U6 (66) | IO_L24P_66 | (625, 1455) | G7 (734, 2229) |
| MCU_D2 | AB3 (66) | IO_L25N_66 | (467, 1549) | C8 (860, 2197) |
| MCU_D3 | AA3 (66) | IO_L25P_66 | (499, 1549) | B8 (891, 2197) |
| MCU_D4 | V2 (66) | IO_L26N_66 | (593, 1581) | G6 (734, 2260) |
| MCU_D5 | U2 (66) | IO_L26P_66 | (625, 1581) | K7 (639, 2229) |
| MCU_D6 | AA1 (66) | IO_L27N_66 | (499, 1612) | J7 (671, 2229) |
| MCU_D7 | Y1 (66) | IO_L27P_66 | (530, 1612) | L8 (608, 2197) |
| MCU_D8 | P6 (66) | IO_L28N_66 | (719, 1455) | H7 (702, 2229) |
| MCU_D9 | N6 (66) | IO_L28P_66 | (751, 1455) | M9 (576, 2166) |
| MCU_D10 | V5 (66) | IO_L29N_D11_OSPID07_66 | (593, 1486) | J8 (671, 2197) |
| MCU_D11 | V6 (66) | IO_L29P_66 | (593, 1455) | M10 (576, 2134) |
| MCU_D12 | AD1 (66) | IO_L30N_D08_OSPID04_66 | (404, 1612) | K8 (639, 2197) |
| MCU_D13 | AC1 (66) | IO_L30P_D10_OSPID06_66 | (436, 1612) | H10 (702, 2134) |
| MCU_D14 | AA2 (66) | IO_L31N_D05_OSPID01_66 | (499, 1581) | H9 (702, 2166) |
| MCU_D15 | Y3 (66) | IO_L31P_D07_OSPID03_66 | (530, 1549) | H8 (702, 2197) |
| MCU_CS | AC4 (65) | IO_L13P_D14_65 | (436, 1518) | E7 (797, 2229) |
| MCU_LB | V9 (65) | IO_L15P_65 | (593, 1361) | A2 (923, 2386) |
| MCU_OE | AE3 (65) | IO_L14N_65 | (373, 1549) | C7 (860, 2229) |
| MCU_UB | V8 (65) | IO_L15N_65 | (593, 1392) | C4 (860, 2323) |
| MCU_WAIT | AB8 (65) | IO_L16N_D27_65 | (467, 1392) | **sem pad na U700** |
| MCU_WE | AE4 (65) | IO_L14P_65 | (373, 1518) | D7 (828, 2229) |

Observação: muitas esferas da U700 são internas (ex.: F10, F12, G9–G11, H9, H10, M10). O escape do lado da MCU é fixo e passa pelas via-in-pads que já existem. Planejar a camada de cada net a partir dessas posições.

## Como executar (método validado no harness SRAM)

1. **Estado real**: o usuário trabalha no Altium sem salvar. Ler a placa com o `dump.pas` rodado na instância aberta, e não o arquivo em disco. Se algo divergir desta tabela, parar e perguntar.
   - Rodar pelo **PowerShell**: `& "C:\Program Files\Altium\AD24\X2.EXE" "-RScriptingSystem:RunScript(ProjectName=<scratch>\Placer.PrjScr|ProcName=<scratch>\dump.pas>Dump)"`. Pelo bash não roda.
   - Os caminhos do projeto de script ficam na memória `altium-script-placement`.
2. **Planejar em Python** (`C:\Users\Vitorino\AppData\Local\Python\pythoncore-3.14-64\python.exe`; o `python` do PATH é o stub da Store):
   - Usar um roteador de congestionamento negociado (PathFinder/A*) em grade de 45° nas camadas 1, 3, 4 e 32.
   - Deixar cada net escolher a esfera entre as candidatas dos bancos 66/67, excluindo GC/HDGC/VRP. A esfera escolhida vira via-in-pad e passa a ser obstáculo em todas as camadas.
   - Usar custo alto de via, para que cada net fique numa camada só.
   - As ferramentas do SRAM podem servir de base, se ainda existirem: `C:\Users\Vitorino\AppData\Local\Temp\claude\s\332633567761\scratchpad\r4\` (`router5.py`, `fix5.py`, `refine5.py`, `chk5.py`, `genapply.py`).
   - Checar a folga de 4 mil contra pads, vias, trilhas e componentes, e também entre as trilhas novas, ângulos e empilhamento Int3/Int4.
   - Gerar a prévia PNG por camada.
3. **Aplicar via DelphiScript**:
   - sobrescrever um `.pas` já registrado no `Placer.PrjScr` (ex.: `place6.pas`);
   - pegar o board com `PCBServer.GetPCBBoardByPath(...)`;
   - usar `PCBServer.PreProcess/PostProcess` balanceados;
   - **nunca** usar `SendMessageToRobots` (pausa o script no debugger) nem `ShowMessage`;
   - gravar o log em arquivo a cada passo;
   - trocar a net de um pad com `P.BeginModify; P.Net:=N; P.EndModify;` e removê-la com `P.Net:=Nil`;
   - camadas: `eTopLayer`, `eMidLayer2` (Int3), `eMidLayer3` (Int4), `eBottomLayer`.
4. **Esquemático**: usar a API SchServer.
   - Criar com `SchObjectFactory(eWire/eNetLabel, eCreate_Default)` e `RegisterSchObjectInContainer`; remover com `RemoveSchObject`.
   - Converter coordenadas com `DxpsToCoord` (o registro guarda em unidades de 10 mil).
   - Achar os objetos pelo UniqueId e marcar `SetModified(True)`.
5. **Não salvar nada**: o usuário revisa e dá Ctrl+S.

## O que NÃO fazer
- Não alterar o placement, os planos, os polígonos, as regras nem outras nets, inclusive o roteamento SRAM já feito.
- Não trocar esferas da U700.
- Não usar pinos GC/HDGC/VRP nem o banco 68.
- Não fazer as duas etapas de uma vez.
