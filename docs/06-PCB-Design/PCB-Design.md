---
title: PCB Design
---

## Overview

**Zander Boward | Team 202 Weather Gadget | Revision L.1**

The LCD display subsystem uses a 95 × 90 mm, two-layer PCB. A PIC18F57Q43 Curiosity Nano connects to the pressure, light, and day/night sensor boards over UART. The PCB carries the display control and power circuitry, and the LCD connects through a removable harness at J6 and J7. A pushbutton selects which sensor reading to display.

The board uses ground pours on both copper layers and 40 mil power traces. Four unplated mounting holes secure the board, and 30 labeled test points provide access for bring-up and debugging. See the [schematic](../04-Schematic/schematic.md) for the circuit and connector pin assignments.

## PCB layout

### Front

![Front copper, silkscreen, and board outline](Display-PCB-Front.png)

### Back

![Back copper, silkscreen, and board outline](Display-PCB-Back.png)

## Fabricated board

### Assembled front

![Assembled PCB from the component side, powered on during LCD checkout](Boward-PCB-Assembled-Front.jpg)

The LCD is running the standalone button checkout in this photo. The final demonstration used the [sensor display firmware](../08-Resources/Resources.md). I installed standard pin headers at J1–J3, J6, and J7 and repaired the damaged D3 pad with a jumper to R9.

### Remaining photos

The bare front, bare back, and assembled back photos are pending.

## Downloads

- [Editable KiCad project ZIP](Display-KiCad.zip)
- [KiCad DRC confirmation for the released board](Revision-L-DRC-Screenshot.pdf)
- [Submitted Gerber and drill ZIP](ZanderBoward202.zip)
