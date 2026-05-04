# RP2350B M1 MCU Module — Standalone Bill of Materials

**Date:** 2026-05-02  
**Version:** 1.0 (Procurement-Ready)  
**Module Name:** M1 — RP2350B MCU Control Domain  
**Purpose:** Minimum functional BOM for first bring-up of RP2350B control and power management logic  

---

## Executive Summary

Module M1 contains the RP2350B microcontroller, its supporting power infrastructure, reference clock, debug connectors, and always-on programming USB interface. This BOM is designed for independent component sourcing via DigiKey; the user will fill in SKU, brand, and pricing data post-generation.

**Key Design Rules:**
- **Passives standardization:** All coupling/decoupling capacitors use 0603 form factor unless noted; all resistors use 0603 1% tolerance
- **Reference clock:** SiTime MEMS oscillator (12 MHz LVCMOS), ±20 ppm preferred, ±25 ppm acceptable
- **Power source:** +5V Standby (from ATX, always-on supply)
- **Regulation:** +5VSB → +3.3V LDO for MCU core + logic + oscillator
- **MCU stepping:** RP2350B **A3 or A4+ ONLY** (errata E9 resolution for GPIO pull-down leakage)

---

## Bill of Materials — M1 (RP2350B Control Domain)

| Category | Item | Qty | Function | Req. Level | Vendor | Package | DigiKey SKU | Unit Price | Total | Notes |
|----------|------|-----|----------|------------|--------|---------|-------------|------------|-------|-------|
| **CORE MCU** | RP2350B | 1 | Dual-core Arm Cortex-M33 MCU, 48 GPIO, 2× I2C | Fixed | RP2350B dist. | QFN-80EP (10×10) | — | — | — | **A3/A4+ stepping required** (no older); 264 KB SRAM, 4 MB flash, 1.8–3.3V nominal |
| **CLOCK/TIMING** | SiTime 12 MHz LVCMOS Osc. | 1 | Precision 12 MHz reference for MCU clock input | Fixed | SiTime | 2.0×1.6 mm (min.) | — | — | — | **±20 ppm preferred**, ±25 ppm acceptable; see oscillator selection section; LVCMOS swing 0–3.3V |
| **POWER REGULATION** | TI LDO (TLV7xx or TPS7xx) | 1 | +5VSB → +3.3V regulation for MCU, logic, oscillator | Fixed | TI | SOT-23-5 or SON-6 | — | — | — | Iout ≥ 250 mA budgeted (100 mA MCU + 40 mA misc. + 70 mA USB + margin); dropout <500 mV |
| **DECOUPLING** | 100 nF cap, +3.3V LVCMOS supply | 2 | Per-pin decoupling (RP2350B pins VDD_3V3 & VDD_MISC) | Required | MLCC multi | 0603, X7R, ±10% | — | — | — | Place within 5 mm of each MCU VDD pin |
| **DECOUPLING** | 100 nF cap, +3.3V LDO output | 1 | LDO output stabilization | Required | MLCC multi | 0603, X7R, ±10% | — | — | — | Placed adjacent to LDO output pin |
| **DECOUPLING** | 100 nF cap, oscillator +3.3V | 1 | Oscillator supply bypass | Required | MLCC multi | 0603, X7R, ±10% | — | — | — | Placed ≤5 mm from oscillator VDD pin |
| **BULK CAPS** | 10 µF cap, +3.3V supply | 2 | Bulk capacitance for transient load steps (MCU active mode) | Required | Low-ESR ceramic | 0603 or 1206, X5R, 10V | — | — | — | Distribute at LDO output and at MCU power module entry point |
| **BULK CAPS** | 22 µF cap, +3.3V supply | 1 | Additional bulk for large load transients (e.g., USB transmission) | Candidate | Low-ESR ceramic | 1206, X5R, 10V | — | — | — | Optional; include if BOM cost allows; improves USB eye diagram |
| **BOOT/RESET** | 10 kΩ resistor, pull-down on NRST | 1 | Boot mode selection (NRST pulled low during reset) | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Ensures clean reset sequencing; ties NRST to GND through RC network |
| **BOOT/RESET** | 10 nF cap, NRST RC network | 1 | Reset debounce filter (1 ms time constant @ 10k + 10n) | Required | MLCC | 0603, X7R, ±10% | — | — | — | Filters noise on NRST pin during power sequencing |
| **BOOT/RESET** | 10 kΩ resistor, BOOT pin pull-down | 1 | Boot source selection (pulled low → USB/SWD loader) | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Enables bootloader access for firmware flashing; can add test pad for override |
| **DEBUG/SWD** | 5-pin SWD header | 1 | Serial Wire Debug interface (SWDIO, SWCLK, GND, VDD_3V3, NRST) | Required | Pin header or pogo | 1.27 mm pitch (2.54 mm alternate) | — | — | — | Picotest headers recommended for reliability; allows JTAG/SWD debugger connection |
| **DEBUG/SWD** | 100 Ω resistor, SWD series termination (opt.) | 2 | Series termination on SWDIO/SWCLK for noise immunity | Candidate | Thin-film | 0603, 1%, 100 mW | — | — | — | Optional; recommended if board > 10 cm or high EMI environment |
| **PROGRAMMING USB** | Micro-USB B receptacle (self-powered) | 1 | Programming and debugging USB interface (VBUS sense, D+, D−, GND) | Fixed | USB connector dist. | Micro-B SMD | — | — | — | **Self-powered device only** (no VBUS drive); RP2350B USB device mode via PHY |
| **PROGRAMMING USB** | 22 Ω resistor, D+ termination | 1 | USB pull-up termination on D+ line | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Enables USB device enumeration (1.5 kΩ weak pull-up on RP2350B internal) |
| **PROGRAMMING USB** | 22 Ω resistor, D− series (opt.) | 1 | Series damping on D− line for EMI | Candidate | Thin-film | 0603, 1%, 100 mW | — | — | — | Optional; improves USB eye diagram on noisy boards |
| **PROGRAMMING USB** | USBLC6-2SC6 ESD diode array | 1 | Bidirectional ESD protection on D+/D−/VBUS | Required | ST or equivalent | SOT-23-6 | — | — | — | Protects USB pins from >8kV ESD; clamping voltage < 6V (meets USB spec) |
| **PROGRAMMING USB** | 10 kΩ resistor, VBUS sense pull-down | 1 | VBUS detection for soft-on/off logic | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Allows RP2350B to sense host USB VBUS for power sequencing feedback |
| **ATX CONTROL** | 10 kΩ resistor, PS_ON pull-up to +5VSB | 1 | PS_ON signal level-shift preparation (ATX control) | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Weak pull-up; RP2350B GPIO drives PS_ON low to trigger PSU on |
| **ATX CONTROL** | 10 kΩ resistor, PWR_OK pull-up (MCU input) | 1 | PWR_OK feedback from PSU (status monitoring) | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Input to GPIO; MCU monitors PSU status (low = PSU error) |
| **ATX CONTROL** | 100 Ω resistor, PS_ON series (MCU GPIO driver) | 1 | Current limiting on PS_ON GPIO output | Required | Thin-film | 0603, 1%, 100 mW | — | — | — | Limits GPIO short-circuit current; open-drain/push-pull compatible |
| **POWER INPUT** | +5VSB header (2-pin) | 1 | +5 V Standby supply input from external ATX regulator | Fixed | Pin header | 1.27 mm or 2.54 mm pitch | — | — | — | Polarity marked clearly; input from M3 (protected distribution module) +5VSB rail |
| **POWER INPUT** | 100 nF cap, +5VSB input bypass | 1 | Transient filtering on +5VSB before LDO | Required | MLCC | 0603, X7R, ±10%, 10V | — | — | — | Placed ≤1 cm from +5VSB header; protects LDO input |
| **GND** | Ground plane / bus | 1 | Common reference (multi-layer PCB recommended) | Fixed | PCB net | — | — | — | — | Star-ground topology for oscillator and programming USB; see layout section |

---

## Clock Source Selection: SiTime MEMS Oscillator

### Why SiTime Over Quartz Crystal?

**Quartz crystal baseline eliminated** per project requirements. SiTime MEMS oscillators provide:
- **Frequency stability:** ±20–25 ppm over commercial temperature range (vs. ±100 ppm typical for quartz)
- **Shock/vibration immunity:** 20× better than quartz per SiTime engineering data
- **Package efficiency:** 2.0×1.6 mm (10× smaller than crystal + load network)
- **No tuning network required:** Crystal load capacitance, ESR, and pulling range eliminated; frequency locked to ±ppm spec at manufacturing

### RP2350B Clock Input Requirements

| Parameter | Specification | SiTime ±20/25 ppm Compliance |
|-----------|---------------|------------------------------|
| Frequency | 12 MHz ±ppm (see below) | ✓ (12.000 MHz ±0.24 kHz @ ±20 ppm) |
| Input level (high) | VDD_3V3 − 0.5 V (> 2.8 V) | ✓ (LVCMOS swing to 3.3 V) |
| Input level (low) | < 0.5 V | ✓ (LVCMOS to 0 V) |
| Rise/fall time | < 5 ns | ✓ (LVCMOS edge rate ~1–2 ns) |
| Input impedance | ~100 MΩ (CMOS gate) | ✓ (Standard LVCMOS) |
| Phase noise | <−100 dBc/Hz @ 1 kHz offset (typ.) | ✓ (MEMS phase noise acceptable) |

**⚠️ Validation Required:** Cross-check RP2350B datasheet clock input timing budget (setup/hold) before final silicon order. SiTime oscillators typically meet or exceed digital clock specs.

### SiTime Part Selection Criteria

**Recommended families for 12 MHz:**

#### Option A: **SiT8008B** (Programmable)
- **Frequency range:** 1–110 MHz (includes 12 MHz)
- **Stability:** ±20 ppm (preferred) or ±25 ppm (acceptable)
- **Package options:** 2.0×1.6, 2.5×2.0, 3.2×2.5, 5.0×3.2, 7.0×5.0 mm
- **Supply voltage:** 1.8–3.3 V continuous (3.3 V nominal compatible)
- **Output:** LVCMOS (0 V to VDD_3V3)
- **Typical part number format:** `SiT8008-12-LS-TS` (12 MHz, LS = LVCMOS slow, TS = tape/reel)
- **Production status:** ACTIVE
- **Use case:** Flexibility for future frequency changes (e.g., if moving to 16 MHz for higher SPI bus clock)

#### Option B: **SiT1602B** (Fixed-Frequency Preset)
- **Frequency:** 52 fixed-frequency presets (12 MHz available)
- **Stability:** ±20 ppm or ±25 ppm
- **Package options:** Same as SiT8008B (2.0×1.6 mm to 7.0×5.0 mm)
- **Supply voltage:** 1.8–3.3 V continuous
- **Output:** LVCMOS
- **Typical part number format:** `SiT1602-12-LS-TS` (12 MHz, LS, TS)
- **Production status:** ACTIVE
- **Use case:** Lower cost than programmable, sufficient for single fixed clock requirement

**Recommendation:** **SiT1602B recommended for v1** (lower cost, sufficient frequency flexibility). Can upgrade to SiT8008B if future firmware requires clock rate adjustment.

### Oscillator Part Number Builder

Use the following format when searching DigiKey or SiTime Direct:

```
SiT[Type]-[Freq]-[Output]-[Temp]-[Package]-[Stability]-[Packaging]
     8008 or      in MHz   LVCMOS  COM    2016 or    PPM       Tape
     1602                          IND    2520
                                        3225
                                        5032
                                        7050
```

**Example Query for DigiKey:**
- Manufacturer: SiTime
- Family: SiT1602B (or SiT8008B)
- Frequency: 12 MHz
- Stability: 25 ppm or 20 ppm
- Supply: 3.3 V
- Output: LVCMOS
- Package: 2.0×1.6 mm (DFN-6) preferred, or 2.5×2.0 mm if cost favorable

---

## Power Regulation: +5VSB → +3.3V

### LDO Selection Criteria

| Spec | Target | Candidate IC (TI) | Notes |
|------|--------|-------------------|-------|
| Input voltage (min) | 4.75 V | TLV7xx or TPS7xx | ATX +5VSB worst-case drop considered |
| Input voltage (max) | 5.5 V | — | Standard ATX +5VSB tolerance |
| Output voltage | 3.3 V ± 2% | — | 3.23–3.37 V acceptable range |
| Quiescent current | < 50 µA | TLV70xx (ultra-low Iq variant) | Standby power budget: <250 mW on 15 W +5VSB rail |
| Dropout voltage | < 500 mV @ 250 mA | TLV7733 or TPS7133 | Allows 5 V input to 3.3 V output with headroom |
| Output current (continuous) | ≥ 250 mA | — | Budgeted current: 100 mA MCU + 40 mA misc. + 70 mA USB + 40 mA margin |
| Package | SOT-23-5 or SON-6 | — | Space-efficient, hand-soldering friendly |
| Load regulation | < 50 mV/A | — | Transient response during USB transmission bursts |

### Current Budget Breakdown

| Consumer | Estimated Current | Notes |
|----------|------------------|-------|
| RP2350B MCU core (active) | 100 mA | Dual-core @ 50 MHz nominal; datasheet Table 5.6 |
| RP2350B I/O logic (GPIO, I2C drivers) | 20 mA | GPIO leakage + I2C transceiver supply |
| SiTime oscillator (LVCMOS output driving MCU input) | 5 mA | Oscillator output buffer + loading RP2350B CLK_IN capacitance |
| Programming USB PHY | 50 mA | Active enumeration + data transfer (peak) |
| SWD/UART transceiver (if used) | 10 mA | Optional debug interface |
| Decoupling transient delivery | ±40 mA margin | Supplied by bulk capacitors; avoids LDO sagging during load steps |
| **Total nominal** | **~185 mA** | — |
| **Design margin budget** | **~65 mA** | Brings total to 250 mA headroom |

### Recommended LDO Part Numbers (TI Preferred)

**Primary choice: TI TLV7133** (or TPS7133)
- Fixed 3.3 V output
- 250 mA continuous, 400 mA surge
- 350 mV typical dropout @ 250 mA (meets requirement at 5.5 V input → 3.3 V output guaranteed)
- SOT-23-5 package (standard surface mount)
- Iq ~60 µA (acceptable for always-on domain)
- DigiKey widely stocked

**Alternate choice: TI TLV70xx (ultra-low Iq for extremely low standby power)**
- Iq ~5 µA (10× lower than TLV7133)
- Output current limited to ~50 mA; recommend only if M1 standby current is critical constraint
- Higher cost; likely not necessary for v1

---

## Decoupling and Bulk Capacitor Strategy

### Capacitor Voltage Ratings and Derating

All capacitors rated for ≥10 V (ATX worst-case + margin) to account for voltage derating in ceramic capacitors.

| Location | Type | Value | Qty | Form Factor | Voltage | ESR Target | Purpose |
|----------|------|-------|-----|-------------|---------|-----------|---------|
| RP2350B VDD_3V3 pin | Ceramic (X7R) | 100 nF | 2 | 0603, ±10% | 10 V | <100 mΩ | High-frequency noise filtering; one cap ≤5 mm of each pin |
| RP2350B VDD_MISC pin (if routed) | Ceramic (X7R) | 100 nF | 1 | 0603, ±10% | 10 V | <100 mΩ | Supply plane decoupling; prevents ground bounce on I/O |
| LDO output bulk | Ceramic (X5R) | 10 µF | 2 | 0603, 10 V | — | <50 mΩ | Transient load response; low ESR critical for sudden GPIO transitions |
| LDO output bulk (additional) | Ceramic (X5R) | 22 µF | 1 | 1206, 10 V | — | <40 mΩ | Optional; improves USB signal integrity if USB activity is heavy |
| Oscillator supply (VDD_osc) | Ceramic (X7R) | 100 nF | 1 | 0603, ±10% | 10 V | <100 mΩ | Isolates oscillator from MCU supply noise |
| +5VSB input (pre-LDO) | Ceramic (X7R) | 100 nF | 1 | 0603, ±10%, 10 V | — | <100 mΩ | Transient input filtering; placed ≤1 cm from +5VSB connector |

### Capacitor Selection Notes

- **X7R dielectric:** Temperature coefficient <±15% over −55 to +125°C; acceptable for non-critical analog reference (MCU digital supply)
- **X5R dielectric:** Temperature coefficient <±15% over −55 to +85°C; preferred for bulk supply capacitors (lower ESR, better transient response)
- **ESR (Equivalent Series Resistance):** Lower ESR improves transient response and reduces voltage ripple during GPIO output transitions (clock edge coupling)
- **Avoid Y5V dielectric:** Poor voltage derating (60–80% voltage derating), not suitable for power supply filtering

---

## Reference Clock PCB Layout Rules

### Physical Placement

1. **Oscillator proximity to RP2350B:**
   - Keep distance from oscillator to RP2350B CLK_IN pin < 1 inch (25 mm) **maximum**
   - Preferred: < 0.5 inch (12 mm) for low jitter coupling

2. **Oscillator bypass capacitor:**
   - 100 nF ceramic placed within **5 mm** of oscillator VDD pin (same side of PCB)
   - Keep bypass cap ground via short stitching vias to ground plane

3. **Clock trace routing:**
   - Dedicated trace (no sharing with other signals)
   - Controlled impedance ~50 Ω if possible (calculate: Z₀ = 377 × h / w, where h = PCB thickness, w = trace width)
   - Avoid parallel routing to high-frequency switching nodes (e.g., buck converter output)
   - If multilayer PCB: route clock on inner layer adjacent to ground plane for shielding

4. **Ground star point for oscillator:**
   - Oscillator GND pin → dedicated via to main ground plane (not floating through resistor networks)
   - Oscillator filter cap ground → same via or very short trace to oscillator GND

5. **Noise avoidance:**
   - Do **not** route clock trace adjacent to buck converter switching node, USB differential pair, or high-current I2C lines
   - Maintain > 0.5 inch clearance from switching edges if routing on same layer

### Example Layout Cross-Section (Recommended 4-Layer PCB)

```
Layer 1 (Top):       Oscillator, cap, SWD header, resistor network (low-speed)
Layer 2 (GND plane): Solid ground reference for oscillator shielding
Layer 3 (VDD plane): +3.3 V distribution (RP2350B supply)
Layer 4 (Bottom):    RP2350B (BGA centroid), LDO, return paths, +5VSB input
```

---

## Debug/Programming Connectors

### SWD Header Pinout (5-pin, 1.27 mm pitch)

```
Pin 1: SWDIO   (RP2350B GPIO pin TBD, open-drain with pull-up)
Pin 2: SWCLK   (RP2350B GPIO pin TBD, push-pull)
Pin 3: GND     (Ground plane connection)
Pin 4: VDD_3V3 (MCU 3.3 V rail; provides ref voltage to debugger)
Pin 5: NRST    (RP2350B NRST pin via RC network; optional hard reset)
```

**Recommended connector:** Picotest pogo headers or through-hole 0.1" headers with right-angle bend (space permitting).

**Debugger compatibility:** Picoprobe (RP2040 based, open-source), CMSIS-DAP, or commercial Segger J-Link (via SWD).

### Programming USB Connector Pinout (Micro-B)

```
Pin 1: VBUS    (Sense only; not driven; allows host PSU detect)
Pin 2: D−      (USB data, 0 V baseline differential)
Pin 3: D+      (USB data, +3.3 V logic; pull-up to 3.3 V via 22 Ω resistor)
Pin 4: ID      (Not used; can leave floating or connect to GND for device-only mode)
Pin 5: GND     (Ground; bulk current return)
```

**ESD Protection:** USBLC6-2SC6 (or equivalent) protects D+/D− from >8 kV contact discharge.

---

## Power Input Connector

### +5VSB Input Header (2-pin, 2.54 mm pitch or custom)

Polarity clearly marked on silkscreen:

```
Pin 1: +5V (Standby supply from M3 module)
Pin 2: GND (Ground return to PSU)
```

**Current rating:** 500 mA continuous budgeted (actual design includes safety margin for future modules).

**Input filtering:** 100 nF bypass cap placed ≤1 cm from header on PCB entry to protect LDO input.

---

## Assembly and Procurement Notes

### RP2350B Stepping Verification (CRITICAL)

⚠️ **RP2350B Errata E9 (GPIO Pull-Down Leakage):** GPIO pull-down impedance ~12 kΩ nominal, leaking ~120 µA per GPIO. Fixed in A3/A4 stepping (available July 2025+).

**Procurement rule:** When ordering RP2350B, specify **stepping A3 or A4 only**; reject A0, A1, A2.

**DigiKey example search filter:**
- Manufacturer: Raspberry Pi
- MPN: RP2350B-RP2350B
- Stepping: A3 or A4 (query vendor for availability; lead time may apply)

### Passive Form Factor Consistency (Bulk Ordering Benefit)

To reduce DigiKey SKU count and enable bulk volume pricing:

- **All 100 nF capacitors:** 0603, X7R, ±10%, 10 V (ceramic)
- **All 10 µF capacitors:** 0603 (if available) or 1206, X5R, 10 V (ceramic)
- **All 22 µF capacitors (optional):** 1206, X5R, 10 V
- **All resistors (except oscillator input termination):** 0603, 1%, thin-film metal-film
- **Pull-up/pull-down resistors:** All 10 kΩ, 0603, 1%
- **Series/termination resistors:** All 22 Ω and 100 Ω, 0603, 1%

**Bulk order discount example:** Ordering 100× units of each part number typically yields 10–20% volume discount on DigiKey.

### Component Lead Times (Typical as of 2026-05)

| Component | Typical Lead Time | Availability | Notes |
|-----------|-------------------|--------------|-------|
| RP2350B (A3/A4+) | 4–8 weeks | Limited | Newest stepping; may require backorder |
| SiTime 12 MHz oscillator | 2–4 weeks | Good | Standard product; stocked by DigiKey |
| TI LDO (TLV7133 or TPS7133) | 1–2 weeks | Excellent | Common device; high inventory |
| MLCC capacitors (0603, standard values) | 1 week | Excellent | Commodity; multiple suppliers |
| Resistors (0603, standard values) | 1 week | Excellent | Commodity; multiple suppliers |
| USB connector (Micro-B SMD) | 2–3 weeks | Good | Standard; multiple vendors (Amphenol, JAE) |
| SWD header (pogo or through-hole) | 1–2 weeks | Good | Custom; allow lead time |

### Thermal Considerations

- **RP2350B thermal dissipation:** QFN-80EP with exposed pad; requires solder paste and reflow oven for reliability. Hand-soldering not recommended; if necessary, use thermal rework station (air-knife preferred over soldering iron).
- **LDO thermal dissipation:** Ptot = (Vin − Vout) × Iout = (5.5 − 3.3) × 0.25 A = 0.55 W max. Package dissipation acceptable in SOT-23-5 without heatsink; board copper pour as heatsink sufficient.
- **PCB thermal management:** Use internal ground plane (Layer 2) and +3.3 V plane (Layer 3) for heat spreading; tie RP2350B exposed pad to ground via multiple vias.

---

## Bill of Materials Cost Template

**Fill in the following table with DigiKey data; copy the BOM table above and add columns:**

| Item | Qty | Part Family | DigiKey MPN | Brand | Unit Price (USD) | Total for 1 unit | Notes |
|------|-----|-------------|-------------|-------|------------------|------------------|-------|
| RP2350B | 1 | RP2350B | — | Raspberry Pi | — | — | A3/A4+ stepping |
| SiTime 12 MHz Osc. | 1 | SiT1602B or SiT8008B | — | SiTime | — | — | ±20 or ±25 ppm |
| TI LDO | 1 | TLV7133 | — | TI | — | — | 250 mA, SOT-23-5 |
| 100 nF cap (+3.3V supply) | 5 | 0603, X7R | — | MLCC (any) | — | — | × 5 units |
| 10 µF cap | 2 | 0603 or 1206, X5R | — | MLCC (any) | — | — | × 2 units |
| 22 µF cap (optional) | 1 | 1206, X5R | — | MLCC (any) | — | — | Optional |
| 10 kΩ resistor | 4 | 0603, 1%, thin-film | — | Metal-film (any) | — | — | × 4 units (pull-ups, pull-downs) |
| 22 Ω resistor | 2 | 0603, 1%, thin-film | — | Metal-film (any) | — | — | × 2 units (USB termination) |
| 100 Ω resistor | 1 | 0603, 1%, thin-film | — | Metal-film (any) | — | — | × 1 unit (PS_ON limiting) |
| 10 nF cap (reset RC) | 1 | 0603, X7R | — | MLCC (any) | — | — | Reset debounce |
| Micro-USB B connector | 1 | Micro-B SMD | — | Amphenol / JAE | — | — | Self-powered device |
| USBLC6-2SC6 ESD array | 1 | USBLC6-2SC6 | — | ST / OnSemi | — | — | SOT-23-6 |
| SWD header (5-pin) | 1 | Picotest or 0.1" header | — | Various | — | — | 1.27 mm pitch |
| +5VSB input header (2-pin) | 1 | 2-pin, 2.54 mm pitch | — | Various | — | — | Polarity marked |
| **SUBTOTAL** | — | — | — | — | — | **TBD** | **User fills in** |
| **Tax (est. 8%)** | — | — | — | — | — | **TBD** | — |
| **Shipping (est. $10)** | — | — | — | — | — | **TBD** | — |
| **TOTAL (1 unit)** | — | — | — | — | — | **TBD** | — |

---

## Procurement Workflow (User Instructions)

1. **Print or copy the BOM table above** into a spreadsheet (Excel, Google Sheets, or LibreOffice Calc).
2. **For each line item:**
   - Search DigiKey for the component family and specifications (e.g., "SiT1602B 12 MHz 25 ppm 3.3V LVCMOS")
   - Fill in the DigiKey MPN, brand, unit price, and extended total
   - Check availability and lead time
3. **Validate quantities:**
   - Most items are × 1 per module; passive quantities are listed (e.g., 5× 100 nF caps for the 5 decoupling locations)
   - If ordering multiple M1 modules, multiply quantities accordingly
4. **Add to cart and place order** through DigiKey or alternate vendor (e.g., Mouser, Arrow).
5. **Verify received components:**
   - RP2350B stepping (A3/A4+)
   - SiTime oscillator frequency and stability (±20 or ±25 ppm)
   - Passive values and tolerances per BOM
6. **Return findings** to the project documentation (e.g., "RP2350B sourced from vendor X, part Y, lead time 6 weeks; oscillator sourced from SiTime Direct with 2-week lead time").

---

## Validation Checklist (Pre-Assembly)

- [ ] RP2350B stepping confirmed A3/A4+ (check datasheet code on package)
- [ ] SiTime oscillator frequency verified 12 MHz ±20/25 ppm (measure with frequency counter or confirm DigiKey spec sheet)
- [ ] LDO output voltage trimmed to 3.3 V ±2% (if adjustable; most fixed LDOs are ±2% factory trim)
- [ ] Decoupling caps installed per BOM (all 100 nF and bulk values in place)
- [ ] Clock trace routed per layout rules (< 1 inch to RP2350B, isolated from switching noise)
- [ ] SWD header continuity verified (SWDIO, SWCLK, GND, VDD_3V3, NRST all connected)
- [ ] Programming USB connector pins verified (D+, D−, GND, VBUS sense)
- [ ] +5VSB input header polarity verified (marked on silkscreen)

---

## References and External Documentation

- **RP2350B Datasheet:** [Raspberry Pi](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) — GPIO, I2C, clock input specifications
- **SiTime Oscillator Product Family:** [SiTime LVCMOS Oscillators](https://www.sitime.com/products/mhz-oscillators/lvcmos-oscillators) — SiT8008B, SiT1602B part selection
- **TI TLV7133 Datasheet:** [TI](https://www.ti.com/product/TLV7133) — LDO electrical specifications, typical application circuit
- **USB 2.0 Specification:** [USB-IF](https://www.usb.org/) — Electrical characteristics for D+/D− termination
- **Project architecture reference:** [modular-bom-architecture.md](modular-bom-architecture.md) — M1/M2/M3/M4 module boundaries
- **USB PD design reference:** [usb-pd-source-design.md](usb-pd-source-design.md) — Power domain and control architecture

---

## Open Questions and Future Work

1. **RP2350B clock input timing budget verification:** Confirm RP2350B datasheet clock setup/hold time vs. SiTime oscillator rise time (~1–2 ns LVCMOS) before final silicon order.
2. **Standby power measurement:** Once assembled, measure M1 standby current @ 5VSB input (should be < 200 mW budgeted; actual will be lower with TLV70xx ultra-low Iq option).
3. **USB device enumeration validation:** Test programming USB enumeration on target host OS (Windows 10+, Linux, macOS) with RP2350B firmware bootloader.
4. **Thermal verification:** Measure RP2350B junction temperature during full-load operation (48 MHz dual-core, active I2C traffic) to ensure < 85°C (datasheet limit).
5. **SWD debugger compatibility:** Test with Picoprobe and commercial J-Link to confirm no timing violations at 2 MHz SWCLK nominal rate.

---

**Document Version:** 1.0  
**Last Updated:** 2026-05-02  
**Status:** Ready for Component Sourcing  
