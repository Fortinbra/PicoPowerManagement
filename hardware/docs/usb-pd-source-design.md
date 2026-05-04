# USB PD Source Port Design

## Date
2026-05-02

## Purpose
Define the USB Power Delivery (USB PD) Source architecture for the PicoPowerManagement board. All USB-C ports must act as PD Source, support independent per-port negotiation, and deliver power profiles appropriate for downstream devices including the Raspberry Pi 5.

Companion module partitioning and preliminary BOM are documented in `hardware/docs/modular-bom-architecture.md`.

---

## Inputs and Constraints

| Parameter | Value |
|---|---|
| USB PD role | Source only (no DRP required) |
| Maximum voltage | 12 V (matches ATX PSU maximum useful DC rail) |
| Required voltage profiles | 5 V / 9 V / 12 V |
| Special profile required | 5 V @ 5 A (25 W) — Raspberry Pi 5 high-power profile |
| Port count | TBD (multiple) |
| Independent negotiation | Yes — plugging/unplugging one port must not disturb others |
| USB PD controller IC | FUSB302MPX (already in library) |
| Host MCU | RP2350 |
| Communication to MCU | I²C |
| PSU input rails available | +12 V, +5 V, +3.3 V from ATX 24-pin connector |

---

## Background: Raspberry Pi 5 Power Requirements

Source: [https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply)

> "USB-C power; 5 V at 5 A (25 W); or 5 V at 3 A (15 W) with a 600 mA peripheral limit"

The RPi5 will negotiate the **5 V / 5 A fixed supply PDO** via USB PD when available. If only 5 V / 3 A is offered, the RPi5 accepts it but limits downstream USB peripheral current to 600 mA.

> **NOTE from RPi docs:** "No Raspberry Pi models support USB-PPS."

This means the RPi5 uses a **USB PD Rev 2/3 Fixed Supply PDO** at 5 V / 5 A — _not_ a Programmable Power Supply (PPS/APDO). PPS is a USB PD 3.0 extension; we do not need to implement it.

---

## Findings

---
### FUSB302MPX Capabilities

The FUSB302MPX is an onsemi USB Type-C port controller with integrated USB PD PHY layer (BMC encoding/decoding on CC1/CC2 pins).

**Key characteristics (high-confidence, based on onsemi product family documentation):**
- Supports: Source, Sink, and DRP roles; configurable by firmware
- Communication: I²C (up to 400 kHz), 4 selectable I²C addresses via ADDR pin → up to 4 devices on a single bus
- VBUS monitoring: comparators and ADC for VBUS state detection
- VBUS switching: **the FUSB302 does NOT switch VBUS directly** — an external power switch (P-FET or load switch IC) is required per port
- USB PD policy engine: **implemented in firmware** on the host MCU (RP2350); FUSB302 handles only the PHY (GoodCRC, SOP framing, BMC encoding)
- Package: 14-pin MLP 2.5 × 2.5 mm (MPX variant)

**Source Capabilities message:** The RP2350 firmware constructs PDOs and commands FUSB302 to transmit the `Source_Capabilities` message. The sink (downstream device) responds with `Request` selecting one PDO. The source then sends `Accept` + `PS_RDY` and enables the corresponding voltage via the external power switch.

**Independent port operation:** Because each port has its own FUSB302 chip (separate CC state machine, separate I²C address), a plug/unplug event on one port does not affect the CC state machine of other ports. VBUS on each port is independently switched. This satisfies the "no power cycling other ports" requirement.

### Power Data Objects (PDOs) Required

USB PD Fixed Supply PDO format (32-bit):

```
[31:30] PDO type = 00 (Fixed Supply)
[29]    Dual-Role Power = 0 (source only)
[28]    USB Suspend Supported = 0 or 1
[27]    Unconstrained Power = 0
[26]    USB Communications Capable = 0 (no USB data on this design)
[25]    Dual-Role Data = 0
[24:22] Unchunked Extended Messages Supported = 0
[21:20] Reserved = 0
[19:10] Voltage in 50 mV units
[9:0]   Max Current in 10 mA units
```

| Profile | Voltage Field | Current Field | PDO hex (approx) | Notes |
|---|---|---|---|---|
| 5 V / 0.9 A | 100 (= 5000 mV) | 90 (= 900 mA) | — | USB default, always advertised |
| 5 V / 3 A | 100 | 300 (= 3000 mA) | — | Standard USB PD 5 V |
| 5 V / 5 A | 100 | 500 (= 5000 mA) | — | RPi5 high-power profile |
| 9 V / 3 A | 180 (= 9000 mV) | 300 | — | Required per design spec |
| 12 V / 3 A | 240 (= 12000 mV) | 300 | — | Max ATX rail utilization |

> **PDO ordering rule (USB PD spec §6.4.1):** The first PDO in the Source_Capabilities message **must** be the 5 V fixed supply PDO. Voltages must be listed in ascending order.

> **Max PDOs per message:** USB PD allows up to 7 PDOs in a single Source_Capabilities message. Our 5 PDOs fit within this limit.

### Power Rail Architecture

The ATX PSU provides:
- +12 V rail → buck-convert to **9 V** (for 9 V PDO)
- +12 V rail → also **12 V PDO directly** (no conversion needed)
- +5 V rail directly → **5 V PDOs** (0.9 A, 3 A, and 5 A profiles)

> **Assumption (medium confidence):** The ATX +5 V rail has sufficient current budget for multiple simultaneous 5 A loads. A typical ATX PSU +5 V rail is rated 15–25 A total. If three ports simultaneously supply RPi5 at 5 A, that is 15 A — at the edge of a mid-range PSU. A per-port budget analysis should be done during schematic capture. Alternatively, a dedicated DC-DC 5 V stage from +12 V could be used for more control.

### Per-Port VBUS Switching

Each port requires a dedicated VBUS switch capable of supplying the selected voltage at the negotiated current. Options:

| Option | Pros | Cons |
|---|---|---|
| Discrete P-MOSFET (e.g., DMG3415U) | Low cost, low Rds(on) | Gate drive needed, more BOM parts |
| Integrated load switch IC (e.g., TPS22860, TCKE805) | Built-in current limiting, OC protection, enable pin | Higher cost, may limit to one voltage |
| High-side power switch (e.g., AP22814) | OVP/OCP built in | Often rated only to 5.5 V → not suitable for 9 V/12 V |

**Likely approach:** Use a discrete P-FET for 9 V and 12 V rails (higher voltage), and an integrated load switch for the 5 V rail for better protection per port. This is an **open question** — see below.

### I²C Address Planning (FUSB302)

The FUSB302 has two address lines providing 4 possible addresses:

| ADDR pin | I²C Address (7-bit) |
|---|---|
| GND | 0x22 |
| VCC | 0x23 |
| SCL | 0x25 |

If more than 4 ports are needed, a second I²C bus on the RP2350 must be used (RP2350 has 2 I²C controllers).

### Firmware Responsibilities (RP2350)

The FUSB302 handles PHY; the RP2350 must implement the USB PD Policy Engine per port:

1. **Attach detection** — detect CC pull-down from sink, determine CC1 vs CC2 orientation
2. **Advertising capabilities** — send `Source_Capabilities` message via FUSB302 after attach
3. **Request handling** — receive `Request` from sink, validate against advertised PDOs
4. **Power transition** — send `Accept`, switch VBUS to requested voltage via GPIO to power switch, wait, send `PS_RDY`
5. **Detach detection** — remove VBUS on CC open/short
6. **Fault handling** — handle `Hard Reset`, voltage faults from power switch

A USB PD policy engine library such as [PD-Buddy Firmware](https://git.clarehamilton.ca/sarah/pd-buddy-firmware) or [usb_pd](https://github.com/Ralim/usb-pd) can be adapted for the RP2350.

---

## Formulas

### Buck Converter: 12 V → 9 V (for 9 V PDO)

For a synchronous buck regulator:

$$V_{out} = V_{in} \times D$$

where $D$ is the duty cycle:

$$D = \frac{V_{out}}{V_{in}} = \frac{9}{12} = 0.75$$

**Inductor ripple current** (peak-to-peak):

$$\Delta I_L = \frac{(V_{in} - V_{out}) \times D}{f_{sw} \times L}$$

**Worked example** (assuming $f_{sw} = 400\ \text{kHz}$, $L = 10\ \mu\text{H}$):

$$\Delta I_L = \frac{(12 - 9) \times 0.75}{400{,}000 \times 10 \times 10^{-6}} = \frac{2.25}{4} = 0.5625\ \text{A}$$

This is ~18% ripple on a 3 A output — acceptable. Use an inductor rated ≥ 4 A DCR.

### VBUS Gate Drive: P-FET Turn-On (9 V / 12 V rail)

For a P-channel MOSFET high-side switch:

$$V_{GS} = V_{gate} - V_{source} = V_{GPIO\_high} - V_{rail}$$

Since GPIO is 3.3 V and the rail is 9 V or 12 V, $V_{GS}$ is negative (turns on P-FET). Ensure the selected P-FET has $V_{GS(th)}$ threshold reachable with this drive level.

At 9 V rail: $V_{GS} = 3.3 - 9 = -5.7\ \text{V}$ → most P-FETs with $|V_{GS(th)}| \leq 4\ \text{V}$ will fully enhance.
At 12 V rail: $V_{GS} = 3.3 - 12 = -8.7\ \text{V}$ → fully enhanced for standard P-FETs.

> A level-shifting gate driver or a resistor/small NPN transistor stage is needed between RP2350 GPIO (3.3 V) and the P-FET gate when the source is at elevated voltage. Direct GPIO control is **not** sufficient for 9 V/12 V high-side FETs.

---

## Recommendation

**Use one FUSB302MPX per USB-C port.** This is the only configuration that satisfies the independent negotiation requirement. Shared CC controllers with multiplexers are complex and risk cross-port interference.

**Advertise these PDOs per port (in order):**
1. 5 V / 0.9 A (mandatory first PDO per USB PD spec)
2. 5 V / 3 A
3. 5 V / 5 A (RPi5 high-power)
4. 9 V / 3 A
5. 12 V / 3 A

**Power switching:** Use a dedicated load switch IC per port for the 5 V rail; discrete P-FET with gate driver for 9 V and 12 V rails.

**9 V generation:** Add a synchronous buck regulator stage from 12 V to 9 V. A single converter can supply all 9 V ports (sized for worst-case concurrent load).

**5 V supply:** Use the ATX +5 V rail directly. Verify PSU +5 V current budget before finalizing port count.

### Risk / Trade-off Table

| Option | Advantage | Risk |
|---|---|---|
| ATX +5 V direct for 5 V PDOs | No conversion loss | ATX +5 V budget may be tight at high port count |
| 12 V → 5 V buck instead | Independent current budget | Extra BOM complexity, thermal dissipation |
| One FUSB302 per port | Full independent operation | I²C address limit at 4 ports per bus |
| Shared VBUS rail per voltage | Fewer inductors | Plugging device on one port may ripple VBUS on others |

---

---

## Update: 2026-05-02 — PSU Selection and Rail Budget Analysis

### Selected PSU: Corsair RM750X (750 W)

| Rail | Max Current | Max Power | Notes |
|---|---|---|---|
| +3.3 V | 25 A | combined 150 W with +5 V | |
| +5 V | 25 A | combined 150 W with +3.3 V | binding constraint for 5 V PDOs |
| +12 V | 62.5 A | 750 W | primary power path |
| +5 V_SB | 3 A | 15 W | standby rail — board keep-alive only |

### Rail Budget per PDO Voltage

**+5 V rail (binding constraint)**

Board overhead (RP2350, FUSB302s, logic): ~0.5 A on 5 V, ~1.0 A on 3.3 V.

$$P_{3.3V,\ board} = 1.0\ \text{A} \times 3.3\ \text{V} = 3.3\ \text{W}$$
$$P_{5V,\ board} = 0.5\ \text{A} \times 5\ \text{V} = 2.5\ \text{W}$$
$$P_{available,\ 5V} = 150\ \text{W} - 3.3\ \text{W} - 2.5\ \text{W} = 144.2\ \text{W}$$
$$I_{available,\ 5V} = \min\left(\frac{144.2\ \text{W}}{5\ \text{V}},\ 25\ \text{A} - 0.5\ \text{A}\right) = \min(28.8\ \text{A},\ 24.5\ \text{A}) = 24.5\ \text{A}$$

**The 25 A current limit is the binding constraint, not the combined wattage cap.**

Maximum simultaneous RPi5 ports at 5 V / 5 A:

$$N_{RPi5} = \left\lfloor \frac{24.5\ \text{A}}{5\ \text{A/port}} \right\rfloor = 4\ \text{ports}$$

This is a realistic maximum assuming all ports are simultaneously sourcing 25 W to RPi5s. In mixed deployments (some ports at 5 V / 0.9 A or 5 V / 3 A) the effective port count is higher.

**+12 V rail (highly available)**

For the 9 V PDO (12 V → 9 V buck, η ≈ 87 %):

$$I_{12V,\ per\ port} = \frac{9\ \text{V} \times 3\ \text{A}}{12\ \text{V} \times 0.87} \approx 2.59\ \text{A/port}$$

At 4 simultaneous 9 V / 3 A ports:
$$I_{12V,\ total} = 4 \times 2.59 = 10.3\ \text{A} \quad \text{(out of 62.5 A available)}$$

For 12 V direct PDO: 3 A per port, up to 20 ports from the 12V rail alone.

**The +12 V rail is not a limiting factor at any reasonable port count for this design.**

### Port Count Recommendation

Given the 5 V rail constraint and target MCU (see §RP2350B below):

| Port count | All ports at 5V/5A | All ports at 9V/3A | All ports at 12V/3A |
|---|---|---|---|
| 4 | 20 A — within ATX 5V | 10.3 A on 12 V — fine | 12 A on 12 V — fine |
| 6 | 30 A — **exceeds ATX 5V rail** | 15.5 A on 12 V — fine | 18 A on 12 V — fine |
| 8 | 40 A — **exceeds ATX 5V rail** | 20.7 A on 12 V — fine | 24 A on 12 V — fine |

**For 6+ ports: the ATX +5 V rail cannot supply simultaneous RPi5 loads. A dedicated 12 V → 5 V buck is mandatory.** The ATX +5 V rail should supply board logic only (RP2350B, FUSB302s, etc.).

### Standby Rail (+5 V_SB)

The +5 V_SB rail at 3 A / 15 W is suitable for an always-on control domain while the main ATX rails are soft-off.

Recommended standby domain (always on):
- RP2350B + 3.3 V regulator
- ATX PS_ON / PWR_OK logic
- Optional telemetry ADC front-end
- One dedicated USB programming port interface

Recommended switched domain (off during soft-off):
- All per-port FUSB302 controllers for output ports
- All VBUS power switches and 12 V/9 V/5 V high-current stages

This avoids accidental CC advertisement while power rails are unavailable and reduces standby complexity. Keep FUSB302 output-port controllers off until PS_ON is asserted and rails are valid.

---

## Update: 2026-05-02 — Soft-Off Behavior and Safe RP2350 Programming Port

### Purpose

Define how the board behaves in ATX soft-off, and add a dedicated USB programming port that cannot backfeed host VBUS.

### Inputs and Constraints

| Item | Requirement |
|---|---|
| MCU power in soft-off | From +5 V_SB |
| PD output ports in soft-off | Must not source VBUS |
| Programming interface | One extra USB port for RP2350 flashing/debug |
| Safety | No backfeed from board rails into host USB VBUS |

### Findings

1. **MCU on +5 V_SB is correct**

Keeping RP2350 alive from +5 V_SB allows clean ATX control (PS_ON) and deterministic startup sequencing.

2. **FUSB302 output-port power should be gated in soft-off**

For this source-only design, no PD negotiation is needed while ATX rails are off. Power-gating output-port FUSB302s simplifies behavior and prevents ambiguous CC states before the main rails are valid.

3. **Add a dedicated programming USB port as a USB device (UFP)**

Use a separate connector for RP2350 programming/debug. Preferred topology:
- USB-C receptacle dedicated to programming
- CC1/CC2 each with 5.1 kOhm Rd to GND (UFP advertisement)
- ESD protection on D+, D-, CC1, CC2
- USB VBUS used only for detect/sense, not tied directly to board 5 V rail

4. **Backfeed rule**

A USB device must not drive upstream VBUS. Therefore the programming connector VBUS shall be isolated from ATX-derived 5 V domains with reverse-blocking.

### Recommended Programming Port Power Topology

**Option A (preferred for safety): self-powered USB device**
- RP2350 always powered from +5 V_SB -> 3.3 V
- Programming port VBUS is connected only to a VBUS_SENSE net (divider to RP2350 GPIO/ADC)
- No power path from board 5 V to connector VBUS

Result: no possible backfeed path into host cable.

**Option B (optional, if USB bus-power fallback is desired):**
- OR +5 V_SB and USB_VBUS through ideal-diode or load-switch-with-reverse-blocking into local 5V_AON
- Never connect 5V_AON directly to connector VBUS
- Include current-limit/inrush control on USB_VBUS path

### Formula Section

#### 1) Standby Power Budget

$$P_{5VSB} = V_{5VSB} \times I_{5VSB}$$

Worked example with conservative assumptions:
- RP2350B + clocks + housekeeping: $I_{MCU} = 90\ \text{mA}$
- 3.3 V regulator loss and glue logic equivalent at 5 V input: $I_{misc} = 40\ \text{mA}$
- Programming USB interface + LEDs + margin: $I_{prog} = 70\ \text{mA}$

$$I_{5VSB,total} = 90 + 40 + 70 = 200\ \text{mA}$$
$$P_{5VSB,total} = 5\ \text{V} \times 0.2\ \text{A} = 1.0\ \text{W}$$

Against RM750X limit ($3\ \text{A}$, $15\ \text{W}$): large margin remains.

#### 2) Backfeed Check Condition

Define reverse leakage from board rail into host VBUS as $I_{rev}$.

Safety target for design verification:
$$I_{rev} \approx 0\ \text{mA} \text{ (only device leakage allowed)}$$

Practical acceptance during validation: measure connector VBUS current with board powered from +5 V_SB and host-side supply removed. Pass if only leakage-level current is observed (uA scale, dominated by protection IC leakage).

### Recommendation

- Keep RP2350 and programming interface on +5 V_SB always-on domain.
- Keep output-port FUSB302s and all high-power stages off during soft-off.
- Add a dedicated USB programming connector implemented as self-powered UFP with VBUS-sense-only (no VBUS power injection).
- Add explicit reverse-blocking component(s) so there is no electrical path from ATX rails to programming-port VBUS.

This gives safe flashing/debug with host protection and avoids accidental PD activity while the PSU is soft-off.

---

## Update: 2026-05-02 — IC Selection and Sourcing Criteria

### Purpose

Define a repeatable component selection method aligned with project procurement preferences.

### Inputs and Constraints

| Item | Requirement |
|---|---|
| Preferred silicon vendor | Texas Instruments (TI) |
| Vendor nationality preference | Prefer American-headquartered companies |
| Avoidance rule | Avoid Chinese chips where practical |
| Preferred distributor | DigiKey |
| Override condition | Technical/safety requirement cannot be met by preferred sources |

### Vendor Classification Rule

Primary basis for identifying Chinese-origin vendors in this project:
1. Corporate headquarters country
2. Legal entity country of the semiconductor vendor

Examples for consistency:
- Texas Instruments (TI): American vendor (preferred)
- Samsung: Korean vendor (non-Chinese)
- Espressif: Chinese vendor

This rule is used for sourcing preference and reporting only; technical safety and electrical fit hard gates still take precedence.

### Findings

Use a weighted scorecard for every major IC decision (buck regulators, load switches, gate drivers, protection ICs).

| Criterion | Weight | Scoring rule (0-5) |
|---|---:|---|
| Electrical/thermal fit | 40% | Meets all limits with margin, passes worst-case calculations |
| Protection/safety features | 20% | OCP/OVP/thermal/reverse-blocking as required by function |
| Supply and lifecycle | 15% | Active lifecycle, stable stock, acceptable lead time |
| Supplier preference | 15% | In-stock or orderable from DigiKey with traceable MPN |
| Vendor preference | 10% | TI highest preference, then other non-Chinese vendors per HQ + legal entity classification |

### Formula Section

For candidate $i$:

$$S_i = 0.40E_i + 0.20P_i + 0.15L_i + 0.15D_i + 0.10V_i$$

where:
- $E_i$ = electrical/thermal fit score (0 to 5)
- $P_i$ = protection/safety score (0 to 5)
- $L_i$ = supply/lifecycle score (0 to 5)
- $D_i$ = DigiKey availability score (0 to 5)
- $V_i$ = vendor preference score (0 to 5)

Worked example:

$$S_{TI} = 0.40(5) + 0.20(4) + 0.15(4) + 0.15(5) + 0.10(5) = 4.65$$
$$S_{alt} = 0.40(5) + 0.20(4) + 0.15(5) + 0.15(3) + 0.10(2) = 4.20$$

Select the highest score, subject to hard gates below.

### Hard Gates (must-pass)

1. Meets absolute electrical limits with design margin for this board.
2. Meets safety/protection needs for the function (for example reverse-blocking where required).
3. Orderable through DigiKey, or exception approved.
4. Non-Chinese source preferred; Chinese-origin ICs require explicit justification note when selected.

### Exception Rule

If no TI or other preferred-vendor part meets the hard gates, select the best technical part and record:
- Why preferred sources failed
- Risk impact (technical, sourcing, compliance)
- Mitigation (second-source, extra qualification, stock strategy)

### Recommendation

Apply this rubric to the pending selections in this order:
1. 12 V to 5 V buck controller/power stage
2. 12 V to 9 V buck
3. 5 V VBUS load switch
4. 9 V/12 V gate driver or level-shift stage
5. Programming-port reverse-blocking protection IC

---

## Source Links

- Raspberry Pi 5 Power Supply Documentation: [https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply)
- RPi5 Product page (confirms 5 V / 5 A / 25 W): [https://www.raspberrypi.com/products/raspberry-pi-5/](https://www.raspberrypi.com/products/raspberry-pi-5/)
- onsemi FUSB302B product family: [https://www.onsemi.com/products/interfaces/usb-type-c/fusb302b](https://www.onsemi.com/products/interfaces/usb-type-c/fusb302b)
- onsemi FUSB302B datasheet mirror (pin and application pages): [https://www.alldatasheet.com/html-pdf/1082784/ONSEMI/FUSB302B/1288/5/FUSB302B.html](https://www.alldatasheet.com/html-pdf/1082784/ONSEMI/FUSB302B/1288/5/FUSB302B.html)
- USB PD Specification Rev 3.2: [https://www.usb.org/document-library/usb-power-delivery](https://www.usb.org/document-library/usb-power-delivery)
- USB VBUS behavior reference (secondary summary): [https://www.beyondlogic.org/usbnutshell/usb2.shtml](https://www.beyondlogic.org/usbnutshell/usb2.shtml)

---

## Open Questions

**Resolved:**
- ~~Port count~~ → 8 ports maximum (I²C limit), 6 ports for v1, design PCB for 8.
- ~~5 V rail source~~ → Dedicated 12 V → 5 V buck mandatory for 6+ ports; ATX +5 V for board logic only.
- ~~MCU~~ → RP2350B (QFN-80, 48 GPIO); provides exactly enough pins for 8 ports with 4 spare.
- ~~Standby topology~~ → RP2350 + programming port on +5 V_SB always-on domain; output-port FUSB302 and power switches gated off in soft-off.
- ~~IC sourcing policy~~ → Scorecard defined with TI preference, American-vendor bias, DigiKey preference, and Chinese-origin exception rule.

**Open:**
1. **12 V → 5 V buck IC selection** — Need 200 W / ~20 A output, 12 V input. Evaluate multi-phase options (TPS543x family, ISL81401, or dual-phase LTC3891). Key specs: efficiency at 20 A, thermal package, availability.
2. **9 V buck IC selection** — 12 V input, 9 V output, up to 24 A (8 × 3 A) worst case. Can share one converter for all 9 V ports or use per-port converters. Trade-off: single large converter vs. per-port isolation.
3. **VBUS load switch for 5 V rail** — Select IC rated for 5 A per port with OCP/thermal shutdown. Candidates: TI TPS22918, Diodes Inc. AP22814, or similar. Verify enable polarity compatibility with RP2350B 3.3 V GPIO.
4. **Gate driver topology for 9 V / 12 V FETs** — NPN level-shift transistor (2N3904 already in library) vs. dedicated gate driver IC. At 8 ports this is 16 discrete transistors — may motivate a driver IC.
5. **PD firmware library** — No known production-ready RP2350 USB PD source library exists as of this writing. Most open source options (PD-Buddy, usb-pd) target RP2040/STM32. Plan to port or write a policy engine. Firmware complexity is the highest risk item.
6. **Over-current / short circuit behavior** — Define per-port fault response: immediate VBUS cutoff, retry after N seconds, report to host MCU via UART.
7. **E-marked cable enforcement for 5 V / 5 A** — USB PD spec requires 5 A cables to be e-marked. FUSB302 can detect e-marked cable via SOP' messaging. Decide: gate 5 A PDO behind e-mark detection, or advertise 5 A unconditionally (simpler, non-compliant but functional in controlled homelab).
8. **RP2350B stepping** — Confirm A3/A4 stepping availability from distributor before ordering to avoid errata E9.
9. **Programming USB connector choice** — USB-C vs Micro-B for service port. USB-C is preferred for availability but requires CC Rd resistors and ESD on CC lines.
10. **Programming port protection IC choice** — Select exact reverse-blocking/load-switch/ideal-diode part and validate leakage + inrush in lab.
