# Schematic

The Revision L.1 schematic shows the protected 9 V input, fixed 5 V regulator, LCD harness, button conditioning, and UART connections. `+VIN` is the protected unregulated input. `+5V` is the fused regulator output. `+5V_LCD` feeds the LCD through the board’s links. The display subsystem uses one regulated 5 V supply.

![Full Revision L.1 display board schematic](Display-Schematic.png)

The fabrication schematic retains the original humidity labels at J3. The demonstrated firmware uses that input for day/night messages. On my assembled PCB, a jumper from D3 pad 2 to R9 pad 2 restores the LED connection after the D3 pad was damaged. Both points are on the `/LED_D3` net.

[High-resolution schematic PDF](Display-Schematic.pdf) · [Editable KiCad project ZIP](../06-PCB-Design/Display-KiCad.zip)
