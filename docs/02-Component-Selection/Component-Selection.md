# Component Selection

| Reference | Selected component | Function |
|---|---|---|
| U1 | Microchip DM164150, PIC18F57Q43 Curiosity Nano | Receives three UART streams and drives the LCD. |
| U2 | TI LM1086CT-5.0/NOPB | Generates the 5 V rail from the protected adapter input. |
| U3 | TI SN74AHC14N | Conditions the pushbutton signal with Schmitt-trigger inputs. |
| DS1 | Newhaven NHD-0216K1Z-FSW-FBW-L | Displays a sensor label and its reading. |
| J4 | DC barrel jack, PJ-002B in KiCad | Connects the 9 V wall adapter. |
| External supply | 9 V DC, 1 A wall adapter | Powers the display subsystem. |

## Selection rationale

### Character LCD

- Advantage. The two rows provide room for a label and value, and the 4-bit interface uses four data pins.
- Drawback. The parallel interface requires a multiwire harness. Contrast depends on the LCD bias circuit.

### Fixed 5 V regulator

- Advantage. A single regulated rail supplies the LCD and the Nano target. The linear regulator needs few external parts.
- Drawback. The regulator dissipates power as heat, increasing with load and input voltage. See the [power budget](../05-Power-Budget/Power-Budget.md).

### Curiosity Nano and button conditioning

- Advantage. The course-supplied board provides the required UARTs and an onboard USB debugger.
- Advantage. U3 provides hysteresis for the RC-filtered pushbutton signal.
- Drawback. The RC filter slows button transitions, so firmware also qualifies a press and waits for release before detecting another.

## PIC18F57Q43 configuration

The final MPLAB X project configures the peripherals in C. All three UARTs use 9600 baud, 8 data bits, no parity, and one stop bit.

| Function | Peripheral | PIC pin or setting |
|---|---|---|
| Pressure | UART1 | RC3 RX, RC2 TX |
| Light | UART3 | RA4 RX, RA3 TX |
| Day/night | UART4 | RD1 RX, RD0 TX |
| LCD control | GPIO | RE0 RS, RE1 E |
| LCD data | GPIO | RD4–RD7, DB4–DB7 |
| Button | Digital input | RB0, active low |
| Missing or stale data | GPIO output | RF2 drives D4 |
| System clock | HFINTOSC | 64 MHz |
| Time base | Timer2 interrupt | 1 ms; firmware samples the button every 10 ms |

[Installed component details](../03-BOM/BOM.md) · [Firmware source](../08-Resources/Resources.md)
