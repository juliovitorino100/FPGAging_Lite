---
name: int6-gndadc-trocado
description: "2026-12-24: Int6 ficou com a net GNDADC (era GND) no PcbDoc e nos Gerbers; corrigido pelo dono no mesmo dia; o DRC não acusa esse erro"
metadata:
  type: project
---

Achado em 2026-12-24, comparando o PcbDoc com o commit 26dc040. **Corrigido pelo dono em 2026-12-24 (PcbDoc 09:43, Gerbers 09:44, zip 09:45) e conferido:** Int6 é todo GND (1014 vias ligadas) e a ilha GNDADC agora fica no Int2 (7 vias ligadas). O estado abaixo é o do commit 4b4dd8a.

- Antes: Int6 (PLANE4) = GND, com uma ilha GNDADC de 0,12 in² (x 2094-2987, y 2083-2613 mil).
- Com o erro: Int6 é uma região única com a net GNDADC (`PLANE4NETNAME=GNDADC`). As 1014 vias de GND estão isoladas dele; só as 7 vias de GNDADC ligam. O `PCB1.GP4` e o zip em `04 - GERBES` têm o mesmo erro.
- A ilha com o mesmo contorno apareceu no Int2 (PLANE1), mas com a net GND. O Int2 também ganhou uma ilha AGND, que está correta.
- O DRC dá 0 curtos e 0 nets abertas, porque o GND continua ligado pelo Int2 e pelos polígonos.

**Decisão do dono (2026-12-24):** a ilha GNDADC é necessária; não propor removê-la.

**How to apply:** depois de mexer em planos, conferir a net de cada região (Polygons6, `POLYGONTYPE=Split Plane`) e, no Gerber negativo, se as vias da net do plano estão sem flash. DRC limpo não basta. Não enviar os Gerbers de 2026-12-24 00:42 para a fábrica.

Ver [[planos-power-int1-int5]] e [[folgas-jlcpcb]].
