# Weather Gadget display subsystem

**Zander Boward · EGR 304 · Team 202**

I designed and assembled the display board for Team 202’s Weather Gadget. The board gives users one place to read atmospheric pressure in hPa, light intensity in lux, and a day/night indication. A pushbutton selects what appears on the 16×2 LCD.

My work covered component selection, schematic and PCB design in KiCad, assembly, and the firmware that receives and displays data from three independently powered boards. The third input was designed for humidity. After that sensor board failed, the system used a second photoresistor to send day/night status through the same UART connection.

- [Block diagram](01-Block-Diagram/Block-Diagram.md)
- [Component selection and microcontroller pins](02-Component-Selection/Component-Selection.md)
- [Bill of materials](03-BOM/BOM.md)
- [Schematic](04-Schematic/schematic.md)
- [Power budget](05-Power-Budget/Power-Budget.md)
- [PCB design and assembly](06-PCB-Design/PCB-Design.md)
- [Hardware V2.0](07-Hardware-V2/Hardware-V2.md)
- [Resources](08-Resources/Resources.md)

[Team 202 project website](https://asu-egr304-2026-f-202.github.io/ASU-EGR304-2026-F-202/)
