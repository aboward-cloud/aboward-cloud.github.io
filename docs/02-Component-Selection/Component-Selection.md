---
title: Component Selection
glightbox: false
---

# Component Selection

**Zander Boward | Team 202: Weather Gadget | LCD Display Board**

## Design requirements and revision

This subsystem receives weather readings from three teammate boards and displays one selected reading and its units. The component choices prioritize a readable character display, a push-button interface, separate UART links, external 9 V power, and practical assembly.

## Final major components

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

## Earlier options considered

Prices are historical comparison estimates. The table above identifies the final components.

### LCD alternatives

| Candidate and historical unit price | Advantages | Disadvantages |
| --- | --- | --- |
| **Adafruit 198 standard 20x4 LCD**<br>$17.95 each<br>![Adafruit 198 standard 20x4 LCD](Comp2.png)<br>[Link](https://www.adafruit.com/product/198) | <ul><li>A readily available character-display option with a documented parallel interface.</li><li>Uses a familiar six-signal character interface; includes a contrast potentiometer and header.</li></ul> | <ul><li>Intended for a 5 V supply, so 3.3 V input thresholds must be checked for the supplied controller.</li><li>A different module requires checking dimensions, backlight load, and firmware timing.</li></ul> |
| **Adafruit 499 RGB 20x4 LCD**<br>$24.95 each<br>![Adafruit 499 RGB 20x4 LCD](Comp3.png)<br>[Link](https://www.adafruit.com/product/499) | <ul><li>Four lines retain the baseline information capacity.</li><li>Color could indicate weather alerts; includes contrast potentiometer and header.</li></ul> | <ul><li>RGB channels add connections and control work beyond the present diagram.</li><li>The 5 V backlight and logic arrangement needs a revised electrical check; multiple lit colors increase current.</li></ul> |

### 5 V regulator alternatives

| Candidate and historical unit price | Advantages | Disadvantages |
| --- | --- | --- |
| **STMicroelectronics L7805CV**<br>$1.08 each<br>![STMicroelectronics L7805CV](Comp4.png)<br>[Link](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) | <ul><li>Fixed output eliminates a feedback-divider adjustment.</li><li>TO-220 through-hole package is convenient for assembly and heat sinking.</li></ul> | <ul><li>The 9-to-5 V drop produces heat proportional to load.</li><li>Requires input headroom and a minimum load; the nominal 1.5 A capability is conditional on thermal design.</li></ul> |
| **Texas Instruments LM2940CT-5.0/NOPB**<br>$2.00 each<br>![Texas Instruments LM2940CT-5.0/NOPB](Comp5.png)<br>[Link](https://www.digikey.com/en/products/detail/texas-instruments/LM2940CT-5-0-NOPB/32575) | <ul><li>Lower dropout gives more input-voltage headroom than a conventional 7805.</li><li>Fixed 5 V output and a TO-220 package suit a through-hole board.</li></ul> | <ul><li>The output capacitor must satisfy its capacitance and ESR requirements.</li><li>Listed out of stock when checked; costs more and offers little thermal advantage at a fixed 9 V input.</li></ul> |
| **STMicroelectronics LM317T, set to 5 V**<br>$1.13 each<br>![STMicroelectronics LM317T, set to 5 V](Comp6.png)<br>[Link](https://www.digikey.com/en/products/detail/stmicroelectronics/LM317T/591677) | <ul><li>Adjustable output can accommodate later rail changes.</li><li>TO-220 package supports straightforward hand assembly.</li></ul> | <ul><li>Adds a resistor divider and its tolerance to the output-voltage design.</li><li>Still dissipates the input-output voltage difference as heat and needs minimum-load verification.</li></ul> |

### External power alternatives

| Candidate and historical unit price | Advantages | Disadvantages |
| --- | --- | --- |
| **Adafruit 63, regulated 9 V / 1 A wall adapter**<br>$8.95 each<br>![Adafruit 63, regulated 9 V / 1 A wall adapter](Comp10.png)<br>[Link](https://www.adafruit.com/product/63) | <ul><li>Provides headroom for the proposed 5 V stage.</li><li>Fixed voltage and a center-positive 5.5/2.1 mm plug make repeatable bench operation convenient.</li></ul> | <ul><li>Requires an AC outlet and a cable.</li><li>Linear conversion dissipates heat.</li></ul> |
| **Triad Magnetics WSU090-0800, 9 V / 0.8 A**<br>$8.03 each<br>![Triad Magnetics WSU090-0800, 9 V / 0.8 A](Comp11.png)<br>[Link](https://www.digikey.com/en/products/detail/triad-magnetics/WSU090-0800/3094975) | <ul><li>9 V output preserves the required barrel input and 5 V linear regulator.</li><li>Lower nominal capacity than the other adapter candidates; final current margin requires the revised power budget.</li></ul> | <ul><li>Its 0.8 A rating offers less reserve than the other candidates.</li><li>The documented full-load ambient range is 0 to 40 C; the 11 mm plug length still needs a mechanical fit check.</li></ul> |
| **Triad Magnetics WSU090-2000, 9 V / 2 A**<br>$12.43 each<br>![Triad Magnetics WSU090-2000, 9 V / 2 A](Comp12.png)<br>[Link](https://www.digikey.com/en/products/detail/triad-magnetics/WSU090-2000/3094951) | <ul><li>9 V output retains the 9 V input.</li><li>2 A source capacity could support more separately fed team boards after a combined power check.</li></ul> | <ul><li>Costs more than the two alternatives and provides unnecessary capacity for this board alone.</li><li>Its 77x48x31 mm body occupies more outlet space; source capacity does not remove regulator heating.</li></ul> |

### DC input jack alternatives

| Candidate and historical unit price | Advantages | Disadvantages |
| --- | --- | --- |
| **Same Sky / CUI PJ-002A**<br>$0.58 each<br>![Same Sky / CUI PJ-002A](Comp13.png)<br>[Link](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-002A/96962) | <ul><li>Retains the part specified in the diagram.</li><li>Through-hole right-angle construction integrates the input onto the PCB.</li></ul> | <ul><li>PCB footprint must match the manufacturer drawing; it is not interchangeable with every barrel jack.</li><li>No inherent polarity protection or cable retention; verify mating dimensions and contact reliability.</li></ul> |
| **Same Sky / CUI PJ-102A**<br>$0.70 each<br>![Same Sky / CUI PJ-102A](Comp14.png)<br>[Link](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-102A/275425) | <ul><li>Provides a right-angle PCB power connection with an internal switch.</li><li>A documented through-hole alternative can be evaluated before board layout.</li></ul> | <ul><li>Requires its own footprint and mating-depth check.</li><li>Costs slightly more than PJ-002A and provides no functional benefit established by this diagram.</li></ul> |
| **Switchcraft 722A panel jack**<br>$4.76 each<br>![Switchcraft 722A panel jack](Comp15.png)<br>[Link](https://www.digikey.com/en/products/detail/switchcraft-inc/722A/109410) | <ul><li>Panel attachment transfers insertion forces to the enclosure.</li><li>Solder eyelets allow flexible placement away from the PCB.</li></ul> | <ul><li>Higher unit cost than the PCB-mounted choices.</li><li>Requires enclosure machining and internal wiring, increasing assembly work.</li></ul> |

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
