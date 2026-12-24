---
name: i2c-separado-roteamento-final
description: "2026-12-21: I2C split (internal I2C1 PB8/PB9, CSKB I2C3 PC0/PC1), CURRENT_*/USART2/I2C_READY/LED on MCU pins chosen by position (rev 2, 27 vias), 45 signal nets routed; power nets left for a later stage"
metadata:
  type: project
---

Applied by script in the open Altium on 2026-12-21 (second machine), saved by the user the same day.

**User decisions:** split the I2C bus, one for the CSKB connector and one for the on-board parts; power pins/nets stay unconnected for now, they belong to a later stage.

**Schematic (my pin choices, checked in the STM32CubeIDE pin database for STM32L4R9ZIJx):**
- Internal bus: I2C1 PB8/PB9 (B4/A3), port harness I2C_BUS, U100 + U200, pull-ups R704/R705 4.7k. Unchanged pins.
- CSKB bus: I2C3 PC0/PC1 (H3/J2, AF4), ports MCU_I2C3_SCL/SDA on sheets 07 and 09, to U900 (TCA9511A) input side, pull-ups R900/R901 10k. The I2C harness was removed from sheet 09.
- OLED stays alone on I2C2 PB10/PB11.
- Pins rev 2 (chosen by physical position on the PCB, after user feedback): CURRENT_VCCINT = PA0 (K3, ADC1_IN5), VCCBRAM = PC3 (J3, IN4), 1V8 = PC2 (H4, IN3), 3V3 = PB1 (J5, IN16); I2C_READY = PE5 (C2); D700/R702 = PB0 (M5, was PA15/B9); D701/R703 = PA5 (L4). Net labels I_VCCINT, I_3V3, LED701 name those nets. Ports on sheet 10 changed to Output.
- USART2_TX/RX = PA2/PA3 (L3/M3, AF7) to J701.
- The user moved R703 up on sheet 07 on 2026-12-21; keep it there.

**User feedback on rev 1 (43 vias, pins picked by schematic order):** too many vias, bad paths, LED pins far away although free pins were near.
**Why:** pin choice decides the routing. **How to apply:** choose free MCU pins by ball position next to the destination, let the router compare candidates, prefer 0 vias and direct paths.

**PCB rev 2:** 45 signal nets, 39.5 in, 327 tracks of 5 mil, 27 vias 13.78/7.87 (LEDs, CURRENT_*, USART2 and BUTTOM with 0 vias; about 8 vias are unavoidable, pads on opposite sides). Unused via on ball B9 removed. Own checker on the live dump: 0 clearance/hole violations, 0 open signal nets, schematic = PCB.
**Status:** the user saved, ran ECO and DRC on 2026-12-21 (19:50-19:53) and then edited some tracks by hand. The DRC listed none of the 45 signal nets as un-routed. **Open:** older shorts EECS/EECLK on Int3 against the vias under U801 (x 2520-2570, y 2226-2426), EEDATA at 1.15 mil from them; power nets, plus NetC107_2 and NetD900_2.

See [[altium-script-placement]] and [[altium-eco-stale-compile]].
