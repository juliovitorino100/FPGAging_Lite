---
name: planos-power-int1-int5
description: Divisão dos planos de alimentação Int1/Int5 e últimas conexões de power (2026-12-22), e como dividir planos negativos por script no Altium
metadata:
  type: project
---

Pedido do dono (2026-12-22): fazer as últimas conexões de alimentação pelos planos Int1 e Int5, que são do tipo Plane (negativo). Os problemas antigos de DRC (EECS/EECLK/EEDATA etc.) ele resolve depois.

Aplicado em memória no PCB1.PcbDoc em 2026-12-22, sem salvar pelo script (conferir se o dono salvou):

- **Int1 (camada 41, PLANE3):** 3.3V (parte de cima, faixa direita e canto inferior direito), 1.8V (parte de baixo e corredor até o TPS65400), 5V (reduzido), VCCINT_1V (estendido até o shunt R300), +5V_CSKB e NetD900_2 (ilhas em cima, junto de Q900/D900).
- **Int5 (camada 40, PLANE2):** 3.3V_FPGA é novo (faixa direita, de baixo e da esquerda). VCCO68_3.3V, 1.8V_FPGA, VCCBRAM_1V, VCC_MCU, 5V_USB e FT232 mantêm a função; só VCCO68 e 1.8V_FPGA cederam a borda.
- 92 vias e 224 trechos de trilha curta. AGND, VDDD, DRTN, AVIN, VCCADC e o sense de 1V vão por trilha, não por plano. EN_MCU foi desviado no Top perto de R209 para caber uma via de VDDD.
- Resultado: 89 linhas abertas de power antes, 0 depois (Altium). GND conferido por geometria, pois a lista de conexões do Altium não mostra GND depois do AnalyzeNet.
- Imagem: `00 - DOCUMENTS/PLANOS_POWER_INT1_INT5.png`.

**Saídas dos shunts (feedback do dono, 2026-12-22):** ele não gostou das saídas feitas com trilhas curtas até as vias e pediu polígono, "algo mais profissional". Em pads de potência, usar polígono sólido no Top com cantos chanfrados e vias em grade regular, nunca trilhas em leque.
- Feito (em memória, sem salvar): polígonos `<net>_L01_P031` a `P034` em R300.1 (VCCINT_1V, 15 vias), R301.1 (VCCBRAM_1V, 5), R302.1 (1.8V_FPGA, 12) e R318.1 (VCCO68_3.3V, 11). O sense (R303.2, R304.2, R305.2, R319.2) sai por trilha própria de 8 mil direto do pad do shunt, fora do polígono.
- Entrada R318.2 (3.3V_FPGA) refeita no mesmo estilo (P047, 11 vias). Em aberto: nas entradas, R306.2/R307.2 (sense) estão dentro do polígono de 1V do dono.
- Imagem: `00 - DOCUMENTS/SAIDAS_SHUNTS.png`.
- Script: criar com `PCBObjectFactory(ePolyObject, ...)`, `Segments[]`, `PourOver := ePolygonPourOver_SameNet`, `Rebuild`, `CopperPourValidate`. Vias novas só contam como ligadas ao plano depois de `InvalidatePlane`/`ValidateInvalidPlanes`; `AnalyzeNet` sozinho mostra linha aberta falsa.

**Entrada de 5V (pedido do dono, 2026-12-22), em memória, sem salvar:** polígonos P035 a P046 em J901/NP903/R909/NP904, Q900, Q901 e D900, no lugar das trilhas (inclusive as que eram do dono no D900). Mantidas as trilhas de gate e as de 20 mil do J901, porque a regra de polígono faz alívio térmico em pad passante.
- **Limite de corrente é componente, não cobre:** D900 (SDM40E20LC-7) é de 400 mA por diodo e R909 (0R 0402) de cerca de 1 A, e todo o 5V da placa passa por eles. Avisado ao dono; decisão dele em aberto.
- Imagem: `00 - DOCUMENTS/ENTRADA_5V_POLIGONOS.png`.
- Script: gravar o log uma única vez no fim. Ler o `job.txt` enquanto o script grava dá EFCreateError e trava o Altium com um diálogo.

**Como fazer por script (DelphiScript):**
- A divisão é feita por tracks sem net na camada 40/41. Remover/adicionar tracks e depois `B.InvalidatePlane(40); B.InvalidatePlane(41); B.ValidateInvalidPlanes;` recria os `eSplitPlaneObject`.
- Regiões novas nascem sem net ou com a net errada: localizar por camada + `BoundingRectangle`, atribuir `S.Net` e validar de novo.
- Depois, `B.AnalyzeNet(net)` em cada net e `B.ViewManager_FullUpdate`.
- Testar antes numa cópia do PcbDoc aberta por `Client.OpenDocument`; fechar com `SD.SetModified(False); Client.CloseDocument(SD)`.

Ver [[i2c-separado-roteamento-final]] e [[altium-script-placement]].
