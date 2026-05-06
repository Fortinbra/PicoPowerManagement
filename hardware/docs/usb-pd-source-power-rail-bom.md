# USB PD Source Power Rail Distribution Module — BOM

**Date:** 2026-05-05  
**Purpose:** Standalone power distribution board for testing multi-port USB PD source architecture with high fidelity to the planned main-board + mezzanine-cell approach. Accepts +12 V from ATX 24-pin connector; ATX +5 V is intentionally not used in this revision.

**Module Scope:**

- ATX 24-pin input connector
- Input protection and filtering (12 V rail; ATX +5 V and +5VSB reserved/unused)
- 12 V → 9 V buck converter (≥3 A output for simultaneous 9 V PDO demands across all test ports)
- Optional global 12 V → 5 V high-current buck converter (legacy bench mode)
- 5 V → 3.3 V LDO regulator (for logic supply)
- Output filtering and bulk capacitance per rail
- Breakout headers for external load connection and mezzanine/port-cell supply
- Test points for voltage monitoring and troubleshooting

**Target Test Scenario (Main-Board Fidelity Mode):**

- Supply 4 simultaneous USB PD single-port test cells, each negotiating up to 5 A @ 5 V with per-cell local conversion.
- Support concurrent 9 V negotiation on secondary test port (3 A @ 9 V).
- Validate per-cell fault isolation and hot-plug behavior between modular cells.

## Fidelity-First Recommendation

To keep tests as close as possible to the final design, use this board in **Main-Board Fidelity Mode**:

- Keep this board focused on shared upstream functions: ATX entry, surge/current protection, and shared intermediate rails.
- Place per-port 5 V conversion and port-level protection on each USB PD cell mezzanine.
- Keep FUSB302 + switching + local bulk on each cell so plug/unplug or faults on one cell do not disturb others.

Use the global 20 A 5 V buck only as a **legacy bench mode** for bulk load testing, not as the default architecture reference.

---

## Bill of Materials (Power Rail Distribution)

| RefDes | Qty | Function | Recommended Part | Package | LCSC / DigiKey | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **INPUT & FILTERING** | | | | | | |
| J1 | 1 | ATX 24-pin Power Connector (input) | TE Connectivity 5-103025-3 or equiv. Molex 39-29-9243 | 24-pin, right-angle | [Molex 0678091041](https://www.digikey.com/en/products/detail/molex/0678091041) | Standard ATX front-panel pitch (4.2 mm). Use +12V (pins 2, 3) and GND (pins 13, 14, 15, 24). ATX +5V/+5VSB are no-connect in this revision. |
| TVS1, TVS2 | 2 | Bidirectional TVS Diode Array (12 V rail protection) | Littelfuse SMBJ12A-LT3G | SMB | [C1391](https://www.lcsc.com/product/C1391) | Clamps transients on +12V line to ≤ 12 V + TVS clamp margin. One per +12V source rail. |
| F1 | 1 | Polyfuse / eFuse (12 V input current limit) | Texas Instruments TPS25983DRCT | WSON-8 | [C5103719](https://www.lcsc.com/product/C5103719) | Switchable eFuse; 5 A target for main 12 V bus. Reduces catastrophic fault energy if output is shorted. |
| F2 | 1 (DNP) | Reserved polyfuse footprint for ATX +5 V path | Littelfuse MINISMDC025F/24 | Chip fuse | [C1370](https://www.lcsc.com/product/C1370) | Do not populate in this revision. ATX +5 V path intentionally unused. |
| C1–C4 | 4 | Bulk Capacitor (12 V, low ESR) | Murata GRM32ER61A226KE19L | 1210 | [C5199](https://www.lcsc.com/product/C5199) | 22 µF, 100 V, X7R. One per 12 V source zone (main input, each buck input). Total ≈ 88 µF bulk at 12 V upstream. |
| C5–C6 | 2 (DNP) | Reserved 5 V input bulk capacitors | Samsung CL32B106KBJNFNE | 1206 | [C39003](https://www.lcsc.com/product/C39003) | Do not populate in this revision unless ATX +5 V path is enabled later. |
| TP_12V_IN, TP_GND | 2 | Test Point (12 V input rail monitoring) | Keystone Electronics 5015 | 3.2 mm TH | [5015](https://www.digikey.com/en/products/detail/keystone-electronics/5015/923897) | Black & Red pair; for oscilloscope and multimeter connections. |
| **12 V → 9 V BUCK CONVERTER** | | | | | | |
| U1 | 1 | Multi-Phase Synchronous Buck Controller (12 V → 9 V) | Texas Instruments TPS543C20 | HTSSOP-24 | [C5103743](https://www.lcsc.com/product/C5103743) | Configurable 2–4 phase, ≥3 A total output @ 9 V; soft-start, current sharing, wide operating margin. Requires external MOSFETs and inductors. |
| Q1–Q2 | 2 | N-Channel MOSFET (buck high-side, 12 V → 9 V) | ON Semiconductor NCP51200HONB-EV | SOIC-8 | Integrated driver; eliminates need for bootstrap. | |
| Q3–Q4 | 2 | N-Channel MOSFET (buck low-side, 12 V → 9 V) | Diodes Inc. DMG3015UDE-7 | SOT-23-6 | [C2839](https://www.lcsc.com/product/C2839) | 30 V, 5 A; Rds(on) ≈ 20 mΩ. Pair with high-side for single 50 mΩ phase. |
| L1–L2 | 2 | Power Inductor (12 V → 9 V buck, 2–4 µH) | Würth Elektronik 74404064 | 7340 | [C72965](https://www.lcsc.com/product/C72965) | 4.7 µH, 5 A rated, low DCR (≈ 35 mΩ). Two inductors for parallel phase configuration. |
| C7–C12 | 6 | Ceramic Capacitor (12 V → 9 V buck rail filtering) | Samsung CL31A226KOHNNNE | 1206 | [C15849](https://www.lcsc.com/product/C15849) | 22 µF, 25 V, X7R. Place 3 × per MOSFET phase (high-side/low-side node smoothing), ≥ 2 on output. |
| C13–C14 | 2 | Output Bulk Capacitor (9 V rail) | Murata GRM32ER61A226KE19L | 1210 | [C5199](https://www.lcsc.com/product/C5199) | 22 µF, 100 V, X7R. Provides transient support on 9 V output. |
| R1–R2 | 2 | Feedback Divider Resistor (9 V feedback network, top) | Stackpole RMCF1206FT10K | 1206 | [C17941](https://www.lcsc.com/product/C17941) | 10 kΩ, 1% tolerance, metal-film. Divider: R1 (top) sets target voltage. For 9 V, use 10k + 1.5k to set 0.6 V feedback. |
| R3 | 1 | Feedback Divider Resistor (9 V feedback network, bottom) | Stackpole RMCF1206FT1K5 | 1206 | [C17857](https://www.lcsc.com/product/C17857) | 1.5 kΩ, 1% tolerance. Divider ratio: 9 V = 0.6 V × (1 + 10k/1.5k). |
| TP_9V_OUT | 1 | Test Point (9 V output rail) | Keystone Electronics 5016 | 3.2 mm TH | [5016](https://www.digikey.com/en/products/detail/keystone-electronics/5016/923898) | Yellow test point; oscilloscope monitoring and multimeter validation. |
| **12 V → 5 V HIGH-CURRENT BUCK CONVERTER** | | | | | | |
| U2 | 1 (optional) | High-Current Synchronous Buck Controller (12 V → 5 V, ≥20 A) | Texas Instruments TPS54x60 (or TPS545A20 for higher phase count) | HTSSOP-24 | [C5103744](https://www.lcsc.com/product/C5103744) | Optional in fidelity mode. Default architecture expects per-cell local 5 V conversion on mezzanine cards. |
| Q5–Q8 | 4 (optional) | N-Channel MOSFET (5 V buck converter stages) | Diodes Inc. DMTH2023UT-7 | DFNWD-6 | [C2915](https://www.lcsc.com/product/C2915) | Optional with U2. Not required when per-cell 5 V bucks are used. |
| L3–L4 | 2 (optional) | Power Inductor (12 V → 5 V buck, 1–2 µH) | Würth Elektronik 74404047 | 7345 | [C72964](https://www.lcsc.com/product/C72964) | Optional with U2. Omit in per-cell conversion mode. |
| C15–C24 | 10 (optional) | Ceramic Capacitor (5 V buck filtering) | Samsung CL32A226KBHNNNE | 1210 | [C15854](https://www.lcsc.com/product/C15854) | Optional with U2 in legacy bench mode. |
| C25–C26 | 2 (optional) | Output Bulk Capacitor (5 V rail) | Murata GRM32ER61A226KE19L | 1210 | [C5199](https://www.lcsc.com/product/C5199) | Optional with U2 in legacy bench mode. |
| R4–R5 | 2 (optional) | Feedback Divider Resistor (5 V feedback network, top) | Stackpole RMCF1206FT10K | 1206 | [C17941](https://www.lcsc.com/product/C17941) | Optional with U2 in legacy bench mode. |
| R6 | 1 (optional) | Feedback Divider Resistor (5 V feedback network, bottom) | Stackpole RMCF1206FT2K4 | 1206 | [C17866](https://www.lcsc.com/product/C17866) | Optional with U2 in legacy bench mode. |
| TP_5V_OUT | 1 | Test Point (5 V output rail) | Keystone Electronics 5016 | 3.2 mm TH | [5016](https://www.digikey.com/en/products/detail/keystone-electronics/5016/923898) | Yellow test point. |
| **5 V → 3.3 V LDO REGULATOR** | | | | | | |
| U3 | 1 (optional) | 3.3 V LDO Regulator (5 V input) | Texas Instruments TPS7X33DBVR | SOT-23-5 | [C5103745](https://www.lcsc.com/product/C5103745) | Optional. Populate only when a local +5 V rail is present on this board (for example optional U2 enabled). |
| C27 | 1 | Input Bypass Capacitor (3.3 V LDO input) | Samsung CL10A105KA8NNNC | 0805 | [C13585](https://www.lcsc.com/product/C13585) | 1 µF, 10 V, X7R. Standard input filter for LDO. |
| C28–C29 | 2 | Output Capacitor (3.3 V LDO output, local supply) | Samsung CL10A105KA8NNNC | 0805 | [C13585](https://www.lcsc.com/product/C13585) | 1 µF, 10 V, X7R. One near U3 output, one near logic consumers. |
| R7 | 1 | Enable Pull-Up Resistor (3.3 V LDO, optional EN pin) | Stackpole RMCF0805FT10K | 0805 | [C17414](https://www.lcsc.com/product/C17414) | 10 kΩ to 3.3 V; enables U3 on power-up. |
| TP_3V3_OUT | 1 | Test Point (3.3 V output rail) | Keystone Electronics 5016 | 3.2 mm TH | [5016](https://www.digikey.com/en/products/detail/keystone-electronics/5016/923898) | Red test point. |
| **OUTPUT BREAKOUT & INTERCONNECT** | | | | | | |
| J2 | 1 | Power Output Header (12V, 9V, 5V, 3.3V, GND distribution) | Samtec TSW-110-07-G-S | 1×10 TH, 2.54 mm | [TSW-110-07-G-S](https://www.digikey.com/en/products/detail/samtec-inc/TSW-110-07-G-S/2234242) | 1 × 10 breakout header, square posts, gold-plated. **Pinout:** 1: +12V_OUT, 2: +9V_OUT, 3: +5V_OUT, 4: +3.3V_OUT, 5–7: GND (multiple return), 8–10: spare/NC. |
| J3 | 1 | Secondary Load Connection Header (for future expansion or direct test hookup) | Samtec TSW-110-07-G-S | 1×10 TH, 2.54 mm | [TSW-110-07-G-S](https://www.digikey.com/en/products/detail/samtec-inc/TSW-110-07-G-S/2234242) | Alternate routing: +12V, +9V, +5V, +3.3V, GND (duplicate). Allows dual test boards or star-grounding to reference. |
| **SUPPORTING PASSIVES** | | | | | | |
| C30–C31 | 2 | Decoupling Capacitor (general-purpose, 100 nF) | Samsung CL10B104KB8NNNC | 0603 | [C1525](https://www.lcsc.com/product/C1525) | 100 nF, 16 V, X7R. Place near TPS543C20 and TPS54x60 IC power pins (bypass). |
| R8–R9 | 2 | Pull-Down Resistor (buck converter soft-start, optional) | Stackpole RMCF0805FT100K | 0805 | [C17731](https://www.lcsc.com/product/C17731) | 100 kΩ, 1%. Slows inrush on power-up if U1/U2 bypass caps are large. |
| TP_GND_PLANE | 1 | Ground Plane Test Point (return path continuity) | Keystone Electronics 5015 | 3.2 mm TH | [5015](https://www.digikey.com/en/products/detail/keystone-electronics/5015/923897) | Black; connects to star ground point for loop analysis. |

---

## Schematic & PCB Notes

### Voltage Output Rail Specifications

| Rail | Source | Regulation | Output Current | Notes |
| --- | --- | --- | --- | --- |
| +12V_OUT | Direct ATX 12V (via F1, TVS1) | Unregulated (but eFuse-protected) | ≤62.5 A | Powers any 12 V peripherals or spare VBUS pathway; also supplies U1 and U2 inputs. |
| +9V_OUT | TPS543C20 buck converter | ±2% @ typical load | ≥3 A | Dedicated 9 V PDO support across all test ports. Compensation network (R1–R3) sets feedback to 9 V. |
| +5V_OUT | Per-cell local buck (default) or TPS54x60 global buck (optional) | ±2% @ typical load | 5 A per cell (default) or ≥20 A shared (optional) | Default fidelity mode: each mezzanine cell converts locally for isolation. Shared 20 A mode remains available for bench stress tests. |
| +3.3V_OUT | TPS7X33DBVR LDO (optional, from +5V) | ±2% @ typical load | ≤500 mA | Optional in this revision. Default mezzanine testing expects logic 3.3 V from control/mezzanine domain, not ATX +5 V. |

### Critical Layout Practices

1. **Ground Plane:** Star-ground from ATX connector GND pins (pin 13, 14, 15, 24) to a central ground plane; distribute to all return paths through short, wide traces (>0.5 mm).

2. **Power Distribution:**
   - +12V input trace: ≥1.27 mm width from J1 to F1, TVS1, C1–C4, U1, U2 inputs.
   - ATX +5V path is reserved and unpopulated in this revision (F2, C5, C6 DNP).
   - Output rails: Separate traces from buck outputs to J2/J3 headers; ≥1.27 mm width for 5 V and 9 V rails to minimize IR drop.

3. **Buck Converter Layout (U1 and U2):**
   - Group gate-drive resistors, bootstrap capacitors, and MOSFET switching node within 12.7 mm of U1/U2 IC.
   - Inductors L1–L2 and L3–L4 placed close to switching nodes (minimize loop inductance).
   - Feedback divider (R1–R3, R4–R6) routed with short traces to feedback pin; no parallel current paths.
   - Bulk capacitors C1–C4 (12 V) placed within 12.7 mm of buck inputs to minimize input transient overshoot.

4. **Output Filtering:**
   - C13–C14 (9 V bulk): within 12.7 mm of U1 output.
   - C25–C26 (5 V bulk): within 12.7 mm of U2 output.
   - J2/J3 placed adjacent to these bulk caps to minimize lead inductance on breakout connections.

5. **Test Points:** Place TP_12V_IN, TP_9V_OUT, TP_5V_OUT, TP_3V3_OUT, and TP_GND_PLANE in a horizontal or vertical strip on the board's top silk layer for easy scope connection.
   - Use large (3.2 mm) pads for test points to reduce mechanical stress during connection/disconnection.

---

## Bring-Up Procedure

### Step 1: Pre-Power Validation

- [ ] Check ATX connector J1 for correct pin assignment (multimeter: GND pin 13, +12V pin 2).
- [ ] Check F1 resistance (should read ∞ when inactive, 0 Ω when active).
- [ ] Check for solder bridges across all ICs and bypass capacitors.
- [ ] Verify no short between +12V and GND planes (expect >1 MΩ with power disconnected).

### Step 2: Power On (ATX in standby, no load)

- [ ] Connect ATX PSU 24-pin connector; leave rails off (PS_ON signal not asserted).
- [ ] Measure TP_12V_IN: should read 0 V (ATX PSU off).
- [ ] Measure TP_3V3_OUT: should read ~0 V unless optional U3 and optional shared +5 V stage are populated.

### Step 3: Enable Main Rail (connect +12V)

- [ ] Assert PS_ON signal on ATX PSU (or jumper PS_ON to GND on motherboard header if available).
- [ ] **Carefully** measure TP_12V_IN: should ramp to ~12 V over ≥1 second (soft-start via F1 eFuse). Record final voltage.
- [ ] If F1 trips (TP_12V_IN stays near 0 V), **immediately** de-assert PS_ON and investigate for shorts. Check U1/U2 inputs for solder bridges.

### Step 4: Verify Buck Outputs (U1, U2)

- [ ] Once TP_12V_IN stabilizes at ≥11.5 V, measure TP_9V_OUT: should ramp to ~9 V ±0.1 V within 2 seconds. Record steady-state value.
- [ ] Measure TP_5V_OUT: should stabilize to ~5 V ±0.1 V. Record steady-state value.
- [ ] Measure TP_3V3_OUT: should stabilize to ~3.3 V ±0.1 V.

### Step 5: No-Load Thermal Check (5 min idle)

- [ ] Verify no ICs are hot to the touch: U1, U2, U3 should be warm but <50°C.
- [ ] Check for any burning smell (indicates failed bypass cap or short).
- [ ] If any component is actively hot: **immediately turn off** and investigate that subsection.

### Step 6: Load Testing (Single Output, Graduated)

- [ ] Connect a 5 A dummy load to one cell output (preferred, per-cell mode) or to J2 pin 3 (+5V_OUT) when using optional shared-buck mode.
- [ ] Measure TP_5V_OUT and TP_GND_PLANE: should hold within 4.75–5.25 V under 5 A load. Record ripple (peak-to-peak) with scope 10 mV/div.
- [ ] Repeat for TP_9V_OUT (connect 1 Ω resistor for 3 A load, measure ripple).
- [ ] Repeat for TP_12V_OUT (no load; measure steady-state ripple).

### Step 7: Multi-Rail Load Test (Worst-Case Scenario)

- [ ] In per-cell mode: simultaneously apply 5 A @ 5 V on four independent cells plus 3 A @ 9 V on one cell and 0.5 A @ 12 V auxiliary load.
- [ ] In shared-buck mode: apply 20 A @ 5 V, 3 A @ 9 V, and 0.5 A @ 12 V loads.
- [ ] Monitor all three output rails with scope: Confirm ±2% regulation at each rail.
- [ ] Record TP_12V_IN under load: should not sag below 11 V (implies adequate PSU capacity and eFuse settings).
- [ ] Verify thermal stability: no ICs exceed 60°C after 10 min continuous load.

### Step 8: Connection to Test Cells (USB PD Port Board)

- [ ] Connect J2 (or J3) breakout header to single-port test cell J2 header via 2.54 mm ribbon cable or discrete wires.
- [ ] Verify pin alignment: J2 pin 1 (this board) → J2 pin 1 (port cell board), etc.
- [ ] Power on and measure port cell supply rails (should track this board's outputs).
- [ ] Proceed with per-port USB PD controller (FUSB302) bringup on the test cell board.

---

## Component Selection Rationale

### Buck Converters: Why TPS543C20 & Optional TPS54x60?

1. **TPS543C20**: Multi-phase capable, integrates gate drivers, supports up to 4 phases. Good for 12 V → 9 V because lower duty cycle (75%) helps phase current sharing. Soft-start and current-limit built in.
2. **TPS54x60 (optional)**: Dedicated high-current buck (≥20 A at higher frequency), lower output noise, common in power distribution. Keep populated only for shared-rail stress testing.

Both are **Texas Instruments** ICs (meets vendor preference) and widely available on DigiKey.

### Why Per-Cell 5 V Buck in Fidelity Mode?

For main-board fidelity, each modular USB PD cell should include its own 12 V → 5 V conversion and local protection:

1. **Fault isolation**: A short or transient on one cell should not collapse 5 V for neighboring cells.
2. **Closer behavioral match**: Mirrors intended mezzanine architecture and per-port modularity.
3. **Cleaner bring-up**: You can validate one cell in isolation, then scale to N cells with repeatable results.

### Why Keep Optional Shared 12V→5V Buck?

ATX +5V is intentionally not used in this revision.  
The optional shared **12V→5V buck** remains useful for consolidated bench stress testing when a single high-current 5 V source is desired on the rail board.

### Why eFuse (TPS25983) Instead of Simple Polyfuse?

1. **Current-limit selectability**: Can dial in exactly 5 A instead of broad 2.5–10 A range of polyfuse.
2. **Faster response**: Sub-millisecond trip time prevents large inrush.
3. **Reversible**: No permanent damage if overcurrent occurs; PCB remains usable for troubleshooting.
4. **Telemetry**: Some eFuse ICs integrate V-I monitors (not TPS25983, but future option).

F2 is kept only as a reserved footprint and is not populated in this revision.

### Why Samtec TSW-110 Headers?

1. **Gold-plated contacts** on square posts: robust for repeated disconnect/reconnect during test iterations.
2. **2.54 mm pitch**: standard breadboard/module interconnection standard across hobby electronics.
3. **10-position** allows future expansion (pins 8–10 spare for additional rails or future sense lines).
4. **Direct mating** with Dupont-style or custom 2.54 mm ribbon connectors (available from any electronics distributor).

---

## Cost Estimate (Component Only, Qty 1)

| Category | Parts | Est. Cost | Notes |
| --- | --- | --- | --- |
| Input & Protection | J1, F1, TVS, bulk caps (C1–C4) | $14–18 | eFuse adds ~$4–5 vs. simple fuse; F2/C5/C6 are DNP in this revision. |
| 12V→9V Buck | U1, MOSFETs, inductors, passives | $20–25 | Multi-phase controller adds cost but enables scaling. |
| 12V→5V Buck (optional) | U2, MOSFETs, inductors, passives | $25–30 | Populate only for shared-rail stress testing. |
| 3.3V LDO | U3, caps, resistors | $3–5 | Standard off-the-shelf component. |
| Breakout Headers & Test Points | J2, J3, TP points | $5–8 | Samtec headers ~$2 each. |
| **TOTAL (PCB Only)** | ~30 base line items (+ optional shared-buck section) | **$45–60 base, $70–90 with optional shared buck** | Assembly labor ~$30–50 if outsourced. |

**PCB Cost:** Estimated $50–100 for 5 boards @ small-lot fabrication (e.g., JLCPCB, Oshpark).  
**Total Assembled Cost (5 boards):** ~$600–900.

---

## Known Limitations & Future Improvements

### Current Design Assumptions

1. **Single ATX PSU input**: Assumes one Corsair RM750X feeding the power-rail board. If multi-PSU redundancy is needed, additional eFuse and OR-ing logic required.
2. **Unregulated +12V output**: Direct from eFuse/TVS. If 12V rail noise becomes an issue, can add secondary buck (TPS54x family) for isolated 12V regulation.
3. **No power telemetry**: Adds low-impedance current-sense resistors to each rail (e.g., Panasonic ERTJ or Vishay CRCW foil-type) for I²C ADC logging.
4. **No fan cooling**: Passive thermal for ≤30 W total dissipation. If optional shared-buck mode runs >30 A equivalent load, active heatsinking and airflow required.

### Planned Extensions

1. **Current telemetry**: Add shunt resistors (1 mΩ precision) on +5V and +9V rails; connect to MCU ADC for power monitoring.
2. **Redundant PSU input**: Add second ATX connector; diode-OR both 12V rails (blocking diode prevents backfeeding).
3. **Output filtering on J2/J3**: Series RC (100 mΩ + 100 nF) between rail and header to reduce EMI when cables are disconnected.
4. **Thermal monitoring**: Add TMP36 or similar temperature sensor on 5 V output to warn if cooling becomes insufficient.

---

## File References

- **Topology Reference**: [usb-pd-source-design.md](usb-pd-source-design.md) — voltage profiles, FUSB302 architecture, per-port switching strategy.
- **Modular Architecture Overview**: [modular-bom-architecture.md](modular-bom-architecture.md) — M1–M4 module definitions, RP2350 control, I²C address planning.
- **Single-Port Test Cell BOM**: [usb-pd-source-single-cell-bom.md](usb-pd-source-single-cell-bom.md) — USB-C receptacle, FUSB302, per-port switches, requires power from J2 on this power-rail board.

---

## Approval & Version History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.3 | 2026-05-05 | GitHub Copilot | Simplified power entry to +12 V only for current testing; marked ATX +5 V path components as reserved DNP. |
| 0.2 | 2026-05-05 | GitHub Copilot | Added main-board fidelity mode for modular/mezzanine testing, made shared 5 V buck optional, and updated test flow for per-cell local conversion. |
| 0.1 | 2026-05-05 | Claude (AI Agent) | Initial draft: ATX input protection, dual buck converters (12V→9V, 12V→5V), LDO, output breakout headers, bring-up procedure. |
