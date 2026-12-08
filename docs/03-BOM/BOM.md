---
title: Bill of Materials — Revision L.1
---

# Bill of Materials — Revision L.1

Alexander Boward | Team 202 Weather Gadget

The table covers the assembled display subsystem. The workbook uses the course BOM template, with quoted prices and quantities from the submitted DigiKey request. Lab and course parts are identified separately. The submitted order totaled $48.57 before tax and shipping, including spares.

[Download the final BOM workbook](Display-BOM.xlsx)

| Reference | Installed part or specification | Source |
|---|---|---|
| C1 | 330nF / 100V (C330C334K1R5TA) | DigiKey |
| C2 | 47uF / 25V (ECA-1EM470) | DigiKey |
| C3, C5, C7 | 100nF / 50V (C315C104K5R5TA) | DigiKey |
| C4 | 22uF / 16V / TANT (T350F226K016AT) | DigiKey |
| C6 | 2.2uF / 25V / TANT (TAP225K025SCS) | Lab stock |
| D1 | 1N5819 (1N5819-E3/54) | DigiKey |
| D2, D3, D4 | RED / 3mm THT (WP710A10ID) | Lab stock |
| DS1 | NHD-0216K1Z-FSW-FBW-L (NHD-0216K1Z-FSW-FBW-L) | DigiKey |
| F1 | 250mA FAST / 125VDC (0251.250MXL) | DigiKey |
| F2 | 500mA FAST / 125VDC (0251.500MXL) | DigiKey |
| J1, J2, J3 | Standard pin headers fitted to the assembly | Installed header stock |
| J4 | DC barrel jack (PJ-002B specified in KiCad) | Exact installed part unconfirmed |
| J5 | SPARE GPIO / NO POWER LOAD (M20-9990845) | DigiKey |
| J6 | Standard pin headers fitted to the assembly | Installed header stock |
| J7 | Standard pin headers fitted to the assembly | Installed header stock |
| R1, R2, R3, R5, R7 | 47k / 0.25W (MFR-25FRF52-47K) | DigiKey |
| R10 | 1k / 0.25W (MFR-25FBF52-1K) | DigiKey |
| R11, R12 | 0R / 10A / AXIAL (ZOR-25-R-52-0R) | DigiKey |
| R6 | 10k / 0.25W (MFR-25FBF52-10K) | DigiKey |
| R8 | 4.7k / 0.25W (MFR-25FRF52-4K7) | DigiKey |
| R9 | 2.2k / 0.25W (MFR-25FRF52-2K2) | DigiKey |
| SW1 | B3F-1000 (B3F-1000) | DigiKey |
| U1 | DM164150 / PIC18F57Q43 / ZB (DM164150) | Course supplied |
| U2 | LM1086CT-5.0/NOPB (LM1086CT-5.0/NOPB) | DigiKey |
| U3 | SN74AHC14N (SN74AHC14N) | DigiKey |
| R13 | 1 kΩ axial LCD contrast resistor | Stock, per PCB annotation |
| External | 9 V DC, 1 A wall adapter | Exact model unconfirmed |

## Order and assembly notes

- The request repeats DigiKey item number `F2311-ND` for both fuses. The linked Littelfuse parts and installed ratings are distinct. F1 is 250 mA and F2 is 500 mA.
- The request includes 8-, 16-, and 28-position header stock. The exact purchased strip used at each substitute connector is unconfirmed.
- Thirty test pads and four mounting holes are fabricated board features.
- Production pricing and receipt counts remain blank where the project records do not establish them.
