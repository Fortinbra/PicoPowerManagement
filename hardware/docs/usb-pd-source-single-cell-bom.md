# USB PD Source Single-Cell BOM

## Date

2026-05-05

## Purpose

Define a complete bench-test bill of materials for one repeatable USB PD source cell. This BOM is intended for a standalone sample board that mirrors a modular main-board + mezzanine architecture, where each cell performs local conversion/protection and receives shared upstream rails and host control signals.

This document is for one cell only. It does not include the RP2350 host MCU board.

---

## Scope and Assumptions

Single-cell scope:

- 1 x USB-C source port
- 1 x FUSB302 PD PHY/controller
- 1 x local 12 V -> 5 V buck stage (default source for 5 V PDO path)
- 1 x switched 9 V path
- 1 x switched 12 V path
- CC-line ESD protection
- local decoupling and output bulk capacitance
- breakout headers for power rails and logic/data/control signals
- test points for CC and VBUS observation

Assumptions:

- +12 V and +3.3 V are supplied externally to this board in default mezzanine mode.
- +9 V is supplied externally when testing shared 9 V distribution.
- External +5 V auxiliary feed is intentionally not used in this revision.
- The board is firmware-controlled by an external MCU over I2C.
- Only one rail enable is asserted at a time: `EN_5V`, `EN_9V`, or `EN_12V`.
- The default FUSB302 I2C address is `0x22` via `ADDR -> GND`.
- This is an evaluation BOM, not the final production-port BOM. The production board may replace discrete switching stages with more integrated protected switches and per-port telemetry.

---

## Recommended Breakout Headers

### J2: Power Breakout Header

Recommended part: Samtec `TSW-110-07-G-S` or equivalent 1x10, 2.54 mm vertical male header

| Pin | Signal | Notes |
| --- | --- | --- |
| 1 | `+12V_IN` | upstream 12 V input for 12 V VBUS path |
| 2 | `GND` | power return |
| 3 | `+9V_IN` | upstream 9 V input for 9 V VBUS path (optional shared-rail feed) |
| 4 | `GND` | power return |
| 5 | `NC` | reserved; external +5 V auxiliary feed not used in this revision |
| 6 | `GND` | power return |
| 7 | `VBUS_OUT` | switched output net that feeds the USB-C receptacle VBUS pins |
| 8 | `GND` | output return reference |
| 9 | `SHIELD` | connector shell / chassis tie option |
| 10 | `SHIELD` | connector shell / chassis tie option |

Default mezzanine-fidelity routing:

- `+12V_IN` feeds the local 5 V buck stage and the 12 V switched path.
- `+9V_IN` remains available for shared 9 V upstream distribution tests.
- Pin 5 on J2 is reserved as `NC` in this revision.

### J3: Logic and Data Breakout Header

Recommended part: Samtec `TSW-110-07-G-S` or equivalent 1x10, 2.54 mm vertical male header

| Pin | Signal | Notes |
| --- | --- | --- |
| 1 | `+3V3` | FUSB302 logic supply |
| 2 | `GND` | logic return |
| 3 | `I2C_SCL` | host to FUSB302 SCL |
| 4 | `I2C_SDA` | host to FUSB302 SDA |
| 5 | `INT_N` | FUSB302 interrupt output |
| 6 | `EN_5V` | enable for 5 V path switch |
| 7 | `EN_9V` | enable for 9 V path switch |
| 8 | `EN_12V` | enable for 12 V path switch |
| 9 | `ADDR_SEL` | optional alternate address strap test point / strap input |
| 10 | `VBUS_TAP` | optional MCU ADC or scope monitor for switched VBUS |

### Recommended Test Points

| Ref | Signal |
| --- | --- |
| TP1 | `CC1` |
| TP2 | `CC2` |
| TP3 | `VBUS_OUT` |
| TP4 | `GND` |

---

## Complete BOM

| RefDes | Qty | Function | Recommended Part | Package / Footprint Class | Notes |
| --- | ---: | --- | --- | --- | --- |
| J1 | 1 | USB-C receptacle | GCT `USB4085-GF-A` | USB Type-C receptacle, SMT | USB2-capable receptacle used in power-only mode; leave D+/D- unconnected |
| U1 | 1 | USB PD PHY / Type-C controller | onsemi `FUSB302BMPX` | WQFN-14 2.5x2.5 mm | Fixed architecture choice for source-only port control |
| U2 | 1 | CC-line ESD protection | TI `TPD2EUSB30DRTR` | SOT-9X3 / DRT | Use on CC1 and CC2 close to connector |
| U3 | 1 | 5 V VBUS load switch | TI `TPS22965DSGR` | WSON-8 / DSG | 5.7 V max, 6 A, soft-started 5 V path |
| U4 | 1 | Local 12 V -> 5 V buck converter | TI `TPS565201DDCR` | SOT-23-6 / DDC | 5 A synchronous buck; default source for `+5V_LOCAL` |
| Q1 | 1 | 9 V high-side switch PFET | Diodes Inc. `DMP3013SFV-7` | SOT-23 | 9 V path switch; verify thermal rise against copper area |
| Q2 | 1 | 12 V high-side switch PFET | Diodes Inc. `DMP3013SFV-7` | SOT-23 | 12 V path switch; verify thermal rise against copper area |
| Q3 | 1 | 9 V PFET gate driver transistor | onsemi `MMBT3904LT1G` | SOT-23 | Low-side gate-pull transistor driven from `EN_9V` |
| Q4 | 1 | 12 V PFET gate driver transistor | onsemi `MMBT3904LT1G` | SOT-23 | Low-side gate-pull transistor driven from `EN_12V` |
| D1 | 1 | VBUS TVS clamp | Littelfuse `SMBJ15A` | SMB | Protects exposed VBUS against connector transients up to 12 V operation |
| J2 | 1 | Power breakout header | Samtec `TSW-110-07-G-S` | 1x10, 2.54 mm TH | Brings in rails and exposes `VBUS_OUT` |
| J3 | 1 | Logic/data breakout header | Samtec `TSW-110-07-G-S` | 1x10, 2.54 mm TH | Brings in logic, I2C, interrupt, and rail-enable signals |
| TP1 | 1 | CC1 test point | Keystone `5015` | SMT test point | Optional but strongly recommended for PD bring-up |
| TP2 | 1 | CC2 test point | Keystone `5015` | SMT test point | Optional but strongly recommended for PD bring-up |
| TP3 | 1 | VBUS test point | Keystone `5015` | SMT test point | For scope and power-up sequencing checks |
| TP4 | 1 | Ground test point | Keystone `5015` | SMT test point | Scope ground reference |
| R1 | 1 | I2C SCL pull-up | Yageo `RC0603FR-072K2L` | 0603 | 2.2 kOhm to `+3V3` |
| R2 | 1 | I2C SDA pull-up | Yageo `RC0603FR-072K2L` | 0603 | 2.2 kOhm to `+3V3` |
| R3 | 1 | `INT_N` pull-up | Yageo `RC0603FR-0710KL` | 0603 | 10 kOhm to `+3V3` |
| R4 | 1 | Default FUSB302 address strap | Yageo `RC0603JR-070RL` | 0603 | 0 Ohm from `ADDR_SEL` to GND for default `0x22` |
| R5 | 1 | 9 V PFET gate pull-up | Yageo `RC0603FR-07100KL` | 0603 | 100 kOhm from Q1 gate to Q1 source |
| R6 | 1 | 12 V PFET gate pull-up | Yageo `RC0603FR-07100KL` | 0603 | 100 kOhm from Q2 gate to Q2 source |
| R7 | 1 | 9 V PFET gate stopper | Yageo `RC0603FR-07100RL` | 0603 | 100 Ohm in series with Q1 gate |
| R8 | 1 | 12 V PFET gate stopper | Yageo `RC0603FR-07100RL` | 0603 | 100 Ohm in series with Q2 gate |
| R9 | 1 | 9 V NPN base resistor | Yageo `RC0603FR-074K7L` | 0603 | 4.7 kOhm from `EN_9V` to Q3 base |
| R10 | 1 | 12 V NPN base resistor | Yageo `RC0603FR-074K7L` | 0603 | 4.7 kOhm from `EN_12V` to Q4 base |
| R11 | 1 | 9 V NPN base pulldown | Yageo `RC0603FR-07100KL` | 0603 | 100 kOhm from Q3 base to GND |
| R12 | 1 | 12 V NPN base pulldown | Yageo `RC0603FR-07100KL` | 0603 | 100 kOhm from Q4 base to GND |
| R13 | 1 | VBUS discharge / bleed | Yageo `RC0603FR-07100KL` | 0603 | 100 kOhm from `VBUS_OUT` to GND |
| R14 | 1 | U4 feedback upper resistor | Yageo `RC0603FR-0720KL` | 0603 | 20 kOhm for 5 V setpoint |
| R15 | 1 | U4 feedback lower resistor | Yageo `RC0603FR-076K8L` | 0603 | 6.8 kOhm for 5 V setpoint |
| C1 | 1 | FUSB302 local decoupling | Murata `GRM188R71C104KA01D` | 0603 | 100 nF on `+3V3` at U1 |
| C2 | 1 | FUSB302 local bulk | Murata `GRM188R61A105KA61D` | 0603 | 1 uF on `+3V3` at U1 |
| C3 | 1 | VCONN local decoupling | Murata `GRM188R71A105KA61D` | 0603 | 1 uF from `+5V_LOCAL` / VCONN source to GND |
| C4 | 1 | 5 V path local bulk | Murata `GRM31CR61A106KA01L` | 1206 | 10 uF near TPS22965 input |
| C5 | 1 | 9 V path local bulk | Murata `GRM31CR71C106KA12L` | 1206 | 10 uF near Q1 source |
| C6 | 1 | 12 V path local bulk | Murata `GRM31CR71E106KA12L` | 1206 | 10 uF near Q2 source |
| C7 | 1 | VBUS output bulk capacitor A | Murata `GRM32ER71E226KE15L` | 1210 | 22 uF, 25 V on switched VBUS output |
| C8 | 1 | VBUS output bulk capacitor B | Murata `GRM32ER71E226KE15L` | 1210 | Second 22 uF output capacitor for transient support |
| C9 | 1 | TVS local HF bypass | Murata `GRM188R71H104KA93D` | 0603 | 100 nF near VBUS clamp and connector |
| L1 | 1 | U4 buck inductor | Würth `74438356022` | 6.0 x 6.0 mm power inductor | 2.2 uH, current rating suitable for 5 A-class operation |
| C10 | 1 | U4 input bulk | Murata `GRM31CR71E106KA12L` | 1206 | 10 uF from `+12V_IN` to GND near U4 |
| C11 | 2 | U4 output bulk | Murata `GRM31CR61A106KA01L` | 1206 | 2 x 10 uF from `+5V_LOCAL` to GND near U4 |
| C12 | 1 | U4 bootstrap capacitor | Murata `GRM188R71A104KA01D` | 0603 | 100 nF bootstrap cap for U4 |

---

## Net-Level Implementation Notes

### J1 USB-C receptacle

Use the connector in power-only mode:

- Tie all VBUS pins together onto `VBUS_OUT`.
- Tie all GND pins together onto `GND`.
- Tie shell pins to `SHIELD`, then optionally bond `SHIELD` to `GND` through a 0 Ohm link or RC network.
- Route `CC1` and `CC2` only to the ESD device and FUSB302.
- Leave D+, D-, SBU, and SuperSpeed pins unconnected for this test cell.

### U1 FUSB302 default strap

Default addressing for one-cell bring-up:

- `ADDR_SEL` strapped to GND through `R4 = 0 Ohm`
- resulting 7-bit address: `0x22`

### Power-Path Intent

- `U4 + L1 + R14 + R15 + C10 + C11 + C12` generate `+5V_LOCAL` from `+12V_IN`.
- `U3` switches the 5 V source path from `+5V_LOCAL`.
- `Q1 + Q3 + R5 + R7 + R9 + R11` switch the 9 V path.
- `Q2 + Q4 + R6 + R8 + R10 + R12` switch the 12 V path.
- Outputs of all three paths meet at `VBUS_OUT`.
- Firmware must guarantee mutual exclusion of `EN_5V`, `EN_9V`, and `EN_12V`.

### What This BOM Intentionally Excludes

These items belong to the larger board, not the single-cell test board:

- ATX connector and board-level rail entry protection upstream of the cell
- shared 12 V -> 9 V converter, if 9 V is generated centrally
- RP2350 MCU and firmware-support circuitry
- cross-cell power arbitration and supervisory logic

---

## Bring-Up Checklist

1. Populate and validate `U4` local 5 V buck first, then enable only one VBUS source path (preferably 5 V path via `U3`).
2. Verify `+3V3`, `I2C_SCL`, `I2C_SDA`, and `INT_N` behavior with J1 disconnected.
3. Confirm FUSB302 enumeration at `0x22` before enabling any VBUS path.
4. Validate CC attach detection with a passive USB-C sink before advertising high-current PDOs.
5. Add 9 V and 12 V path population only after 5 V source behavior is stable.

---

## Open Risks

1. `DMP3013SFV-7` is acceptable for a bench-test cell, but the final production board should re-check Rds(on), thermals, and gate-drive margin against the actual copper area and surge profile.
2. `USB4085-GF-A` is a practical receptacle for a test board, but if you want a tighter power-only footprint for production, replace it with the final chosen power-only USB-C connector family.
3. Advertising `5 V @ 5 A` remains a firmware and cable-policy decision. Hardware alone does not make the design USB-IF compliant for 5 A operation.
