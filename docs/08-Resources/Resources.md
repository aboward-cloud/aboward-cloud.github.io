# Resources

[Download the final MPLAB X project](Sensor_Display.X.zip). Extract the archive and open `Sensor_Display.X` in MPLAB X. The project targets the PIC18F57Q43 Curiosity Nano and was built with XC8 3.10.

The demonstration used a bare assembly with no 3D-printed parts.

## Display UART interface

Each input uses 9600 baud, 8 data bits, no parity, and one stop bit. The boards share signal ground and have separate power supplies. Check the header orientation before wiring.

| Input | Message example | LCD value |
|---|---|---|
| J1 | `PRESS,1013.2` | 1013.2 hPa |
| J2 | `LIGHT,250` | 250 lux |
| J3 | `TOD,DAY` or `TOD,NIGHT` | DAY or NIGHT |

Terminate each message with LF. CRLF is also accepted.
