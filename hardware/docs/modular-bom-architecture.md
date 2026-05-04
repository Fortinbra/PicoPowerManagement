# Modular Hardware Architecture and BOM by Module

## Date
2026-05-02

## Purpose
Define separable hardware modules for PicoPowerManagement and provide a starter bill of materials (BOM) per module. The architecture must support 6 ports in v1, scale to 8 ports, and ensure one port's power draw events do not destabilize other ports.

Experimental scaling path for exceeding the current 8-device I2C address limit is documented in `hardware/docs/i2c-mux-port-expansion-experiment.md`.
Alternative USB PD controller/driver exploration with RP2350B as the only fixed requirement is documented in `hardware/docs/rp2350b-only-usb-pd-controller-options-experiment.md`.

---

## Inputs and Constraints

| Parameter | Value |
|---|---|
| MCU | RP2350B (48 GPIO) |
| PSU interface | ATX (RM750X baseline) |
| Standby domain | +5VSB powers MCU/control domain |
| Port count | 6 populated in v1, 8 max footprint |
| PD controller | One FUSB302 per output USB-C port |
| Per-port independence | Required (electrical and control isolation) |
| Sourcing preference | TI first, prefer American HQ/legal entity vendors, avoid Chinese chips where practical |
| Preferred distributor | DigiKey |
| RP2350B reference clock policy | SiTime MEMS oscillator preferred; no quartz crystal baseline |

---

## Module Definitions

### Module M1: MCU and Supporting Components (Always-On Control)

Scope:
- RP2350B MCU domain
- 12 MHz MEMS oscillator (SiTime preferred), decoupling, reset/boot strapping
- SWD debug header
- UART host connector
- +5VSB -> 3.3 V regulation
- Programming USB device port interface (self-powered topology)

Primary interfaces:
- To M2: `PS_ON`, `PWR_OK`
- To M4: I2C buses, per-port interrupts, per-port enable lines
- To programming connector: USB D+/D- and VBUS sense only

### Module M2: ATX PSU Connector and Control Interface

Scope:
- 24-pin ATX input connector
- Rail breakout: +12 V, +5 V, +3.3 V, +5VSB, GND
- `PS_ON` control path and `PWR_OK` monitor path

Primary interfaces:
- To M1: logic signals (`PS_ON`, `PWR_OK`)
- To M3: raw power rails and return paths

### Module M3: Power Protection and Distribution

Scope:
- Input protection and filtering for +12 V and +5VSB domains
- Reverse-polarity and surge strategy (TVS/eFuse/hot-swap where required)
- Distribution from high-current 5 V rail and 9 V rail generators to port modules
- Board-level current/voltage telemetry points

Primary interfaces:
- To M4: protected rail feeds per port cell
- To M1: telemetry sense lines

### Module M4: Repeatable USB PD Port Cell (xN)

Scope per port:
- USB-C receptacle (power-only source role)
- FUSB302 controller and CC network
- Per-port VBUS switching elements for 5 V, 9 V, and 12 V offerings
- Per-port current limiting/fault containment
- Per-port local bulk and high-frequency decoupling

Primary interfaces:
- To M1: I2C, `INT_N`, and 3 enable controls (`EN_5V`, `EN_9V`, `EN_12V`)
- To M3: protected upstream rail feeds
- To load: isolated VBUS output and CC signaling

---

## Detailed Module BOM (v0.2)

Status legend:
- `Fixed`: architecture-locked item
- `Required`: needed for first electrical bring-up
- `Candidate`: preferred part family selected, exact MPN pending
- `TBD`: not selected

### M1 BOM: RP2350B Always-On Control Module

#### RP2350B Minimum BOM (must-have for first bring-up)

This is the minimum component set to boot RP2350B, program firmware, and control ATX soft power.

| Group | Item | Qty | Requirement | Preferred source class | Notes |
|---|---|---:|---|---|---|
| Core | RP2350B MCU | 1 | Fixed | Raspberry Pi | QFN-80 package assumed |
| Clock | MEMS oscillator, 12 MHz LVCMOS (SiTime preferred) | 1 | Required | SiTime preferred | Crystal is intentionally excluded |
| Power | +5VSB -> 3.3 V regulator | 1 | Required | TI preferred | Size for MCU + always-on logic margin |
| Power | Regulator input/output bulk caps | 2-4 | Required | Any reputable | Per regulator stability requirements |
| Power | 100 nF decoupling at MCU power pins | 8-14 | Required | Any reputable | Final count from schematic pin mapping |
| Boot/Debug | SWD header (3.3 V, SWDIO, SWCLK, GND, RESET) | 1 | Required | Any | Keep accessible in enclosure |
| Boot/Debug | RUN/RESET pull network | 1 set | Required | Any | Deterministic startup/reset behavior |
| USB programming | Dedicated programming USB connector | 1 | Required | Any | Separate from PD output ports |
| USB programming | USB ESD array for D+, D-, CC1, CC2 | 1 | Required | TI/onsemi/Nexperia preferred | For host-side programming safety |
| USB programming | VBUS sense divider + filter to MCU input | 1 set | Required | Any | Sense-only, no backfeed path |
| ATX control | PS_ON output conditioning network | 1 set | Required | Any | Open-drain style behavior preferred |
| ATX control | PWR_OK input conditioning network | 1 set | Required | Any | Level-safe to 3.3 V domain |

#### SiTime oscillator policy (no crystal)

Clock-source decision for M1:
- Use a SiTime MEMS oscillator family device for the RP2350B reference clock.
- Do not use a quartz crystal in this design baseline.

Selection criteria for the RP2350B reference oscillator:
1. LVCMOS output compatible with RP2350B reference clock input.
2. Frequency target: 12 MHz (project default for RP23xx firmware/tooling assumptions).
3. Stability: start with +/-20 ppm class or better over the selected temperature range.
4. Voltage: 1.8 V to 3.3 V capable part preferred for inventory flexibility.
5. Package: 2.0x1.6 mm or 2.5x2.0 mm preferred for routing density.

Initial candidate families from SiTime product pages:
- SiT8008 family: 1 to 110 MHz, +/-20/25/50 ppm options, production.
- SiT1602 family: fixed-frequency low-power family, +/-20/25/50 ppm options, production.

Assumption note:
- Exact oscillator phase-noise and startup-time limits for RP2350B boot mode should be verified against the RP2350B datasheet electrical requirements before final MPN lock.

### M2 BOM: ATX Connector and Control Module

| Function | Qty / board | Requirement | Preferred vendor class | Part status | Notes |
|---|---:|---|---|---|---|
| ATX 24-pin connector | 1 | Required | Major connector vendors | Candidate | Existing library symbol/footprint present |
| ATX terminal bulk capacitance near connector | 2-6 | Required | Any reputable | TBD | Input decoupling and surge energy support |
| PS_ON pull resistor network | 1 set | Required | Any | TBD | Pull-up to +5VSB and MCU-controlled pull-down path |
| PWR_OK input conditioning | 1 set | Required | TI preferred if comparator used | TBD | Divider, clamp, optional Schmitt/comparator |
| Connector-side EMI/filter passives | 1 set | Candidate | Any | TBD | Populate as needed after EMI pre-scan |

### M3 BOM: Protection and Distribution Module

| Function | Qty / board | Requirement | Preferred vendor class | Part status | Notes |
|---|---:|---|---|---|---|
| +12 V input TVS | 1 | Required | Littelfuse/Bourns/Nexperia preferred | TBD | Clamp for connector/transient events |
| +5VSB input TVS | 1 | Required | Littelfuse/Bourns/Nexperia preferred | TBD | Protect always-on control rail |
| High-current eFuse/hot-swap on 5 V power rail | 1 | Required | TI preferred | Candidate | TPS25983 class under evaluation |
| 12 V -> 5 V high-current converter stage | 1 | Required | TI preferred | Open shortlist | Size for multi-port concurrent load |
| 12 V -> 9 V converter stage | 1 | Required | TI preferred | Open shortlist | Shared 9 V rail for all ports |
| Rail current sense amplifiers | 2-3 | Candidate | TI preferred | TBD | +12 V, +5 V rail telemetry |
| Rail bulk capacitance banks | per rail | Required | Any reputable | TBD | Sized from transient target |
| Distribution fusing/polyfuse strategy | 1 set | Candidate | Any | TBD | Evaluate serviceability vs trip behavior |

### M4 BOM: Repeatable USB PD Port Cell Module (per port)

| Function | Qty / port | Requirement | Preferred vendor class | Part status | Notes |
|---|---:|---|---|---|---|
| USB-C receptacle | 1 | Required | Major connector vendors | Candidate | Existing library footprint available |
| USB PD controller/PHY | 1 | Required | onsemi (baseline) | Fixed | FUSB302MPX baseline for v1 |
| 5 V load switch with OCP/thermal | 1 | Required | TI preferred | Open shortlist | Per-port fault containment |
| 9 V path switch (P-FET + driver) | 1 set | Required | TI/Nexperia preferred | Open shortlist | Separate control from other ports |
| 12 V path switch (P-FET + driver) | 1 set | Required | TI/Nexperia preferred | Open shortlist | Separate control from other ports |
| Port ESD protection (VBUS/CC) | 1 set | Required | TI/onsemi/Nexperia preferred | TBD | Protect connector-facing lines |
| Local bulk capacitor | 1-2 | Required | Any reputable | TBD | Port-local energy buffer |
| Local HF decoupling | 3-6 | Required | Any reputable | TBD | Close to controller and switches |
| Fault/status LED (optional) | 1 | Optional | Any | TBD | Optional per-port debug aid |

### Module Quantity Roll-up (v1=6 ports, max=8 ports)

| Item class | Fixed qty | Per-port qty | Total @6 ports | Total @8 ports |
|---|---:|---:|---:|---:|
| USB-C output receptacles | 0 | 1 | 6 | 8 |
| FUSB302 controllers | 0 | 1 | 6 | 8 |
| 5 V load switches | 0 | 1 | 6 | 8 |
| 9 V path switch sets | 0 | 1 | 6 | 8 |
| 12 V path switch sets | 0 | 1 | 6 | 8 |
| Port ESD sets | 0 | 1 | 6 | 8 |
| RP2350B MCU | 1 | 0 | 1 | 1 |
| ATX connector | 1 | 0 | 1 | 1 |
| 12 V->5 V converter stage | 1 | 0 | 1 | 1 |
| 12 V->9 V converter stage | 1 | 0 | 1 | 1 |

---

## Per-Port Independence Design Rules

To prevent one port from disturbing others:

1. Use per-port high-side switches with current limit and thermal shutdown.
2. Use controlled slew-rate/soft-start on each port's VBUS enable path.
3. Add local bulk capacitance per port, not only at rail source.
4. Route star-distributed power from M3 to each M4 instance (avoid daisy-chain feed between ports).
5. Keep per-port return paths low-impedance and symmetric.
6. Fault latch-off must be per-port; never global-disable all ports unless PSU-level fault.

---

## Formula Section

### 1) BOM Scaling with Port Count

For any part class:

$$Q_{total} = Q_{fixed} + N_{ports} \times Q_{per\_port}$$

Worked examples:
- FUSB302 count: $Q_{fixed}=0$, $Q_{per\_port}=1$
- At $N_{ports}=6$: $Q_{total}=6$
- At $N_{ports}=8$: $Q_{total}=8$

### 2) Shared-Rail Droop During Port Load Step

Approximate instantaneous droop on shared source rail:

$$\Delta V \approx I_{step}R_{path} + \frac{I_{step}\Delta t}{C_{bulk,eff}}$$

Where:
- $I_{step}$ = load current step from one port
- $R_{path}$ = effective source-to-port path resistance seen at distribution node
- $\Delta t$ = step duration before control loop/bulk response
- $C_{bulk,eff}$ = effective bulk capacitance supporting the node

Worked example (5 V rail target):
- $I_{step}=5\ \text{A}$
- $R_{path}=10\ \text{m}\Omega$
- Allowable droop budget: $\Delta V_{max}=0.25\ \text{V}$
- Resistive drop: $I_{step}R_{path}=0.05\ \text{V}$
- Remaining capacitive budget: $0.20\ \text{V}$
- If $\Delta t = 100\ \mu s$:

$$C_{bulk,eff} \geq \frac{I_{step}\Delta t}{\Delta V_{cap}} = \frac{5\times100\times10^{-6}}{0.20}=2500\ \mu F$$

Implication: either provide substantial distributed bulk capacitance or reduce effective $I_{step}$ via load-switch soft-start/current limiting to keep inter-port disturbance low.

### 3) Oscillator Frequency Error from Stability (ppm)

Reference clock absolute error approximation:

$$\Delta f = f_{nom} \times \frac{ppm}{10^6}$$

Worked example for a 12 MHz clock:
- At +/-20 ppm: $\Delta f = 12{,}000{,}000 \times 20/10^6 = +/-240\ \text{Hz}$
- At +/-50 ppm: $\Delta f = 12{,}000{,}000 \times 50/10^6 = +/-600\ \text{Hz}$

This gives a practical comparison metric when choosing between SiTime ppm options for the RP2350B reference clock.

---

## Recommendation

Adopt a strict module boundary strategy with one repeatable M4 port cell and a protected, centralized M3 rail distribution module.

For the MCU reference clock, use a SiTime MEMS oscillator baseline and keep quartz crystal solutions out of the default BOM.

Implementation order:
1. Freeze M1 interfaces and standby domain behavior.
2. Freeze M2 connector/control circuitry and signal levels.
3. Select M3 protection + buck ICs using the project sourcing rubric.
4. Finalize one M4 schematic cell, then replicate 6x (v1) with footprints for 8x.
5. Validate per-port fault isolation and rail droop in bench tests before full population.

---

## Source Links

- RP2350 datasheet index: https://www.raspberrypi.com/documentation/microcontrollers/rp2350.html
- USB PD specifications: https://www.usb.org/document-library/usb-power-delivery
- onsemi FUSB302B product page: https://www.onsemi.com/products/interfaces/usb-type-c/fusb302b
- Existing project design note: ./usb-pd-source-design.md
- SiTime LVCMOS oscillator families: https://www.sitime.com/products/mhz-oscillators/lvcmos-oscillators
- SiTime SiT8008 family page: https://www.sitime.com/products/mhz-oscillators/lvcmos-oscillators/sit8008
- SiTime SiT1602 family page: https://www.sitime.com/products/mhz-oscillators/lvcmos-oscillators/sit1602

---

## Open Questions

1. Which TI part will be selected for 12 V -> 5 V at ~200 W peak requirement?
2. Which TI/non-Chinese preferred part will be selected for 12 V -> 9 V rail?
3. Which per-port 5 V load switch best balances OCP behavior and thermal margin at 5 A?
4. For 9 V/12 V switching, is discrete level shift acceptable at 8 ports or should a driver IC be used?
5. What is the pass/fail rail droop target per output rail during a single-port hot-plug or load transient?
6. Which telemetry set is mandatory for v1 (per-port current, rail current, temperatures)?
7. Which exact SiTime 12 MHz MPN should be locked for v1 (package, voltage, and ppm class), after RP2350B electrical-limit cross-check?
