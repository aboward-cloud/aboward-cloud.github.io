---
title: Power Budget
glightbox: false
---

## Overview
A power budget ensures that a systems power supply and voltage regulators are qualified to power everything on the board. This is accomplished by calculating the power requirments of each component and comparing said requirments to the power supply.

The 9 V, 1 A wall adapter supplies the display subsystem through J4. F1 protects the input, D1 provides reverse-polarity protection, and U2 regulates the supply to 5 V. F2 protects the regulated output. Each sensor board has its own supply.

[Download the course-template power budget](Display-Power-Budget.xlsx)

## Estimated 5 V demand

| Load | Typical estimate | High estimate |
|---|---:|---:|
| Curiosity Nano target | 15 mA | 50 mA |
| LCD logic | 1.5 mA | 2.5 mA |
| LCD backlight | 20 mA | 25 mA |
| U3 and button bias | 0.1 mA | 1 mA |
| 5 V indicators and LCD contrast | 1.4 mA | 9 mA |
| **Total** | **38 mA** | **87.5 mA** |

The LCD datasheet lists 1.5 mA typical and 2.5 mA maximum for logic at 5 V and 25 °C, and 20 mA typical for the backlight. I used 25 mA as a backlight allowance. The Nano entries are planning allowances for the target running at 64 MHz. The indicator estimate allows for simultaneous loads, including D4. The other board currents are estimates based on the schematic and conservative allowances. [LCD datasheet](https://newhavendisplay.com/content/specs/NHD-0216K1Z-FSW-FBW-L.pdf) · [Nano user guide](https://ww1.microchip.com/downloads/en/DeviceDoc/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf)

## Conclusions

- **5 V rail**. The 87.5 mA high estimate becomes 109.4 mA with a 25% reserve. This is below the 500 mA F2 rating and the regulator’s 1.5 A datasheet rating. Regulator capacity depends on cooling and operating conditions.
- **9 V input**. Adding 10 mA for regulator ground current and 2 mA for D2 gives a 99.5 mA high input estimate. With reserve, the input requirement is 124.4 mA, about 1.12 W at 9 V. This is below the 250 mA F1 rating and leaves about 876 mA of rated adapter capacity.
- **Regulator heat**. At 87.5 mA, the 9 V to 5 V drop gives about 0.35 W of pass-element dissipation before the drop across D1. Including the ground-current allowance gives approximately 0.44 W before D1. The estimate supports the regulator choice and gives a value to check during thermal testing. [LM1086 datasheet](https://www.ti.com/lit/ds/symlink/lm1086.pdf)

The budget supports the selected supply and fuse ratings for the estimated operating load. These calculations describe steady-state demand. Startup and regulator temperature would need bench checks. Battery life is inapplicable because the subsystem is wall-powered.
