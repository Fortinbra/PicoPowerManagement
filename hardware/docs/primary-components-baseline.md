# Research Template

## Title
Primary Components Baseline for PicoPowerManagement

## Date
2026-05-02

## Request
Create the first hardware research document using the same template style as software research notes and evaluate whether the currently listed primary components are sufficient.

## Context and Constraints
- Primary MCU: Raspberry Pi RP2350
- USB controller(s): FUSB302
- Primary input source: 24-pin ATX PSU connector
- Deployment target: compact homelab systems (mini PC and SBC ecosystem)
- Current top-level schematic file exists but has no populated symbols yet

## Questions to Answer
1. Are RP2350 + FUSB302 + ATX 24-pin enough to define the primary hardware architecture?
2. What additional primary component groups are usually required for a reliable board bring-up?

## Sources Reviewed
- Link: https://www.raspberrypi.com/products/rp2350/
- Notes: RP2350 device family reference and ecosystem entry points.
- Link: https://www.raspberrypi.com/documentation/microcontrollers/
- Notes: RP2350 documentation portal (datasheet/technical references from vendor docs index).
- Link: https://www.onsemi.com/products/interfaces/usb-type-c/fusb302b
- Notes: FUSB302B USB Type-C controller product page and key capability summary.
- Link: https://www.intel.com/content/www/us/en/support/articles/000025865/processors.html
- Notes: Public ATX power connector context and rail expectations are widely referenced; exact rail-current budget must match chosen PSU and connector implementation.

## Findings
Your listed parts are important, but they are not yet a complete primary component set for a robust board design.

Likely missing primary component groups:

1. Power conversion and regulation chain
- High-voltage rail intake conditioning from ATX rails.
- Buck regulators for system rails (typically 5 V and 3.3 V).
- Possibly low-noise LDO rails for analog/reference domains.

2. Power-path protection and input safety
- Input fuse or eFuse.
- Reverse-polarity and transient protection strategy.
- TVS/ESD protection on exposed interfaces.

3. MCU support essentials
- Decoupling capacitor network per RP2350 power pins.
- Boot/strap pull resistors and reset network.
- SWD/programming and debug header access.
- External clocking choice if required by your timing/peripheral needs.

4. USB-C and policy-path companions
- Correct CC path and role behavior around FUSB302 implementation.
- VBUS power switching elements (load switch or MOSFET stage) where applicable.
- ESD protection on USB data and CC lines.

5. Measurement and telemetry front-end
- Voltage/current sensing path (shunt + amplifier or dedicated monitor IC) for power statistics.
- Temperature sensing strategy (local or distributed sensors).

6. Downstream control interfaces
- Level shifting or buffering for any control signals that exceed MCU IO limits.
- Isolation strategy if noisy grounds or long external runs are expected.

7. System reliability and serviceability
- Power-good/supervisor IC where needed.
- Status LEDs and minimal local diagnostics.
- Test points for key rails and serial/control interfaces.

## Options Considered

### Option 1
Keep current component list as the primary architecture definition.
- Pros:
  - Fast initial planning.
  - Minimal up-front BOM complexity.
- Cons:
  - High risk of missing required support circuitry.
  - Incomplete for power integrity and safety review.
- Risks:
  - Board spins due to missing power/protection/debug essentials.

### Option 2
Treat RP2350 + FUSB302 + ATX as core anchors, then add a required-primary-components checklist before schematic population.
- Pros:
  - Better first-pass completeness.
  - Lower bring-up and reliability risk.
  - Easier review with explicit design domains.
- Cons:
  - More early design work.
  - Longer initial architecture phase.
- Risks:
  - Slight schedule overhead now, lower rework later.

## Recommendation
Use Option 2.

Your three listed parts should be considered anchor components, not a complete primary architecture. Before full schematic entry, create and review a "required primary components" checklist with power conversion, protection, MCU support, USB protection/switching, telemetry, and debug/serviceability sections.

## Formula Section

### Formula 1: Rail Power Budget
Short derivation:
- Power on each rail is voltage times current.
- Total board power is the sum across rails.

Equation:
- P_rail = V_rail x I_rail
- P_total = Sum(P_rail)

Practical worked example:
- Assume 5.0 V rail at 2.0 A and 3.3 V rail at 1.2 A.
- P_5V = 5.0 x 2.0 = 10.0 W
- P_3V3 = 3.3 x 1.2 = 3.96 W
- P_total = 10.0 + 3.96 = 13.96 W

Units and assumptions:
- Voltage in V, current in A, power in W.
- Assumes steady-state draw, excludes startup transients.

### Formula 2: Regulator Input Power and Loss (switching regulator)
Short derivation:
- Output power is delivered load power.
- Input power depends on efficiency.
- Regulator loss is input minus output.

Equation:
- P_out = V_out x I_out
- P_in = P_out / eta
- P_loss = P_in - P_out

Practical worked example:
- For a 5.0 V rail at 2.0 A, P_out = 10.0 W.
- With eta = 0.90, P_in = 10.0 / 0.90 = 11.11 W.
- P_loss = 11.11 - 10.0 = 1.11 W.

Units and assumptions:
- eta is unitless efficiency (0 to 1).
- Useful for thermal planning and regulator package selection.

## Implementation Notes
- Start a "primary-components-checklist" section in the schematic planning phase.
- Assign one owner per domain: power, USB, MCU-support, telemetry, and protection.
- Review against datasheet mandatory pin/support requirements before layout.

## Open Questions
1. Will the ATX input use only 12 V and 5 V rails, or full multi-rail usage including 3.3 V?
2. Do you need USB Power Delivery negotiation beyond basic Type-C role detection?
3. What current range must be measured for power statistics accuracy targets?
4. Is isolation required on any downstream control or telemetry interfaces?

## Next Actions
1. Draft a required-primary-components checklist as the next hardware doc update.
2. Define target rail-current budgets for normal and peak startup modes.
3. Select candidate regulator, protection, and sensing ICs for first-pass schematic capture.
