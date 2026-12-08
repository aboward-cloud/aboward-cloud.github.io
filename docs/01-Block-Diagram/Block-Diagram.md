# Block Diagram

A 9 V wall adapter feeds the board through J4. U2 produces the 5 V supply for the Curiosity Nano, LCD, and button conditioning circuit. J1 through J3 carry UART signals and ground. Each sensor board has its own power supply.

![Final display subsystem block diagram](Display-Block-Diagram.png)

| Requirement | Implementation |
|---|---|
| Receive three independent readings | J1/UART1 receives pressure, J2/UART3 receives light, and J3/UART4 receives day/night. |
| Display one value at a time | The PIC writes the selected reading and unit to DS1. |
| Select a reading with a button | SW1 and the U3 conditioning circuit feed RB0. Each qualified press advances to the next screen. |
| Identify a missing or stale reading | D4 lights if the selected input has no valid reading or its reading is at least five seconds old. |
| Power the subsystem from a wall adapter | The 9 V source enters J4, passes through F1 and D1, and is regulated to 5 V by U2. |

[Zoomable PDF](Display-Block-Diagram.pdf) · [Editable diagram source ZIP](Display-Block-Diagram-Source.zip)
