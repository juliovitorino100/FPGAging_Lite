# Flash B602 no MCU, MCU em 3,3 V (aplicado em 2026-12-10)

A flash W25Q128JVEIM (B602, 2,7–3,6 V) saiu do banco 68 da FPGA e passou para o MCU (STM32L4R9, OCTOSPI1).
Para isso, o MCU passou a 3,3 V. Os bancos 66 e 67 da FPGA (barramento FMC) continuam os mesmos e passam a VCCO 3,3 V.

## Por que é válido
- Na XCSU35P, os bancos 66 e 67 são HD (VCCO de 1,2 a 3,4 V; DS930). Só o banco 47 é HP.
- O banco 66 tem pinos multifunção de configuração, mas M[2:0] = 010 (Master SPI_32) usa só o banco 0, com a U205 a 1,8 V. A UG860 permite VCCO de 1,2 a 3,3 V no banco multifunção quando o modo de configuração não o usa.
- Os pinos OCTOSPI escolhidos foram conferidos no DS12023 Rev 5, tabelas 16 e 17.

## Decisões
- VCCO_66 e VCCO_67 foram para a net **VCCO68_3.3V**, depois do shunt R318.
  - O U303 passa a medir todo o I/O de 3,3 V da FPGA (bancos 66, 67 e 68).
  - O R302 (1.8V_FPGA) passa a medir só VCCAUX e os VCCO 0/45/46/47/65.
- VCC_MCU = 3,3 V. É o canal 4 do TPS65400, e a sequência de energização não mudou.

## Esquemático
| Folha | Mudança |
|---|---|
| 02 | R217: 15k → 75k (ERA-2AEB753X). R218: 12k → 24k (RT0402BRD0724KL). VCC_MCU = 0,8 × (1 + 75/24) = 3,3 V. O resto do canal 4 já era igual ao dos canais de 3,3 V. |
| 04 | Portas de alimentação dos VCCO 66/67 e dos capacitores C267–C269 e C277–C279: 1.8V_FPGA → VCCO68_3.3V. Títulos dos bancos 66/67 trocados para "3.3V". |
| 05 | Saíram o bloco do harness FLASH e os rótulos FLASH_* das esferas F9/G9/A7/A8/H8/H9, que agora estão livres. Título do banco 68 e notas 1, 3 e 4 atualizados. |
| 06 | B602.8 (VCC), C600 e C601: 3.3V_FPGA → VCC_MCU, mesmo domínio do MCU. |
| 07 | Entrou o harness FLASH (copiado da folha 05, ligado à porta FLASH da folha 06). PF6–PF10 e PC11 foram ligados à flash e entrou uma nota com as AFs. |

## Pinagem da flash no MCU (OCTOSPI1, porta 1)
| Sinal | Pino | Esfera U700 | AF | Pad B602 |
|---|---|---|---|---|
| FLASH_CLK | PF10 | G3 | AF3 | 6 |
| FLASH_CS (NCS) | PC11 | A9 | AF5 | 1 |
| FLASH_IO0 | PF8 | F1 | AF10 | 5 |
| FLASH_IO1 | PF9 | G4 | AF10 | 2 |
| FLASH_IO2 | PF7 | F5 | AF10 | 3 |
| FLASH_IO3 | PF6 | F2 | AF10 | 7 |

Os pinos alternativos PA2/PA3/PB1/PB0/PA7/PA6 ficam do lado oposto do BGA, longe da B602, e não foram usados.

## PCB (aplicado no documento aberto, sem salvar)
- Foram removidos os 6 vias de fanout da flash na U201 (F9, G9, A7, A8, H8 e H9), e os pads ficaram sem net.
- O ECO já tinha atualizado os vias dos VCCO 66/67. O via da esfera F2 foi trocado à mão para VCCO68_3.3V.
- **C274** (47 µF do banco 0, 1.8V_FPGA) estava no Bottom sobre o via da F2 (VCCO_67), o que dava curto entre 3,3 V e 1,8 V.
  - Foi movido para (420,0; 1486,5) mil, rot 180, no Bottom, sobre um par de vias 1.8V_FPGA e GND, ao lado do C264.
  - Era a única posição livre para um 0603 sob a BGA perto desse ponto. Por ser capacitor de bulk, a posição é pouco crítica.
- Roteamento da flash (largura de 4 mil, 10 vias novas):

| Net | Caminho |
|---|---|
| FLASH_IO0 | Via em F1 → Int3, por cima do MCU → via acima do pad 5 → Top |
| FLASH_IO3 | Via em F2 → Bottom → via à esquerda do pad 7 → Top |
| FLASH_CLK | Via em G3 → Int4 → via em (1400; 2370) → Top até o pad 6 |
| FLASH_IO1 | Via em G4 → Int4, por baixo da B602 → via à direita do pad 2 → Top |
| FLASH_IO2 | Só no Top. A esfera F5 não pode ter via-in-pad, porque o MCU_A5 passa por ela na Int4. Sai pelo canal entre as fileiras E e F, passa acima da B602 e desce pelo lado direito até o pad 3. |
| FLASH_CS | Via em A9 → Bottom (y = 2135) → via à direita do pad 1 → Top |

- Verificado com o dump vivo do PCB:
  - Clearance de 4 mil sem violações.
  - Cada net FLASH_* forma uma só ilha, do MCU até a B602.
  - Nenhum via ou trilha com net diferente do pad que toca.

- Ajuste manual feito depois, em 2026-12-10:
  - Os vias do lado da B602 (IO0, IO3, IO1 e CS) passaram a ficar dentro dos pads.
  - O IO0 desce em diagonal na Int3. O IO3 e o IO1 ficaram com trechos mais curtos.
  - O IO2 foi redesenhado no Top.
  - Conferido depois: as 6 nets continuam completas.
  - Ponto a olhar no DRC: o IO2 no Top, perto de (1015; 2402) mil, fica no limite de 4 mil do pad 2 do C712 (VCC_MCU).

Imagem: `FLASH_NO_MCU_ROTEAMENTO.png` (Top, Int3, Int4, Bottom; nets da flash em vermelho).

## Pendências
1. ~~Salvar a folha 02 e o PCB~~ (feito em 2026-12-10).
2. ~~Rodar o Update PCB de novo~~ (feito, sem erro).
   - O erro "Object reference not set to an instance of an object" vinha das listas de net que o script deixou desatualizadas no PCB em memória. Sumiu depois de salvar e reabrir o PCB.
3. Rodar Tools » Design Rule Check.
4. Atualizar `FPGA/VCC.xlsx`: Vcco_66 e Vcco_67 = 3,3. A planilha estava aberta no Excel.
5. XDC: bancos 66/67 com IOSTANDARD LVCMOS33. Tirar as restrições da flash nos pinos F9/G9/A7/A8/H8/H9.
6. Firmware:
   - Habilitar a FMC só depois que o 3.3V_FPGA estiver estável. No HD, a entrada aceita no máximo VCCO + 0,55 V.
   - Configurar a OCTOSPI1 com as AFs da tabela acima.
7. Os capacitores C267 e C277 (47 µF, 6,3 V, X5R) agora trabalham a 3,3 V e perdem capacitância por DC bias. Avaliar se ainda basta.

Backups: `*.bak-antes-flash-mcu` nas folhas 02, 04, 05, 06 e 07 e no PCB1.PcbDoc.
