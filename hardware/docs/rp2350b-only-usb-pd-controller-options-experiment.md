# Experimental Research: RP2350B-Only Hard Requirement and USB PD Controller Alternatives

## Date
2026-05-02

## Purpose
Explore a hypothetical architecture where RP2350B is the only fixed silicon requirement. Evaluate alternative USB PD controller and driver/protection combinations using the existing project selection criteria.

This document is exploratory and does not make a final architecture decision.

---

## Inputs and Constraints

| Parameter | Value |
|---|---|
| Hard requirement | RP2350B only |
| USB role | Source-focused multi-port PD design |
| Existing policy engine option | RP2350B firmware + TCPC/PHY |
| Existing sourcing rubric | Technical fit first, TI preferred, non-Chinese preferred where practical, DigiKey preferred |
| Vendor classification basis | Vendor HQ + legal entity country |
| Port scaling context | 6 ports v1, up to 8 baseline (higher in experiments) |

---

## Findings

### Candidate Controller Families

1) TCPC/PHY + RP2350 policy engine (firmware-heavy)
- TI TUSB422 (ACTIVE) as TCPCi-style port controller
- NXP PTN5110 (ACTIVE) as TCPC-compliant PD PHY
- onsemi FUSB307B as USB Type-C/PD port-controller family candidate (details to verify directly from vendor datasheet)

2) Integrated PD controller approach (firmware-light)
- TI TPS25751 (ACTIVE): integrated USB Type-C/PD controller with configurable behavior
- TI TPS25750 exists but is not recommended for new designs (NRND), therefore deprioritized

### Companion Driver and Protection Candidates

- TI TPS25983 eFuse/hot-swap (2.7 V to 26 V, up to 20 A class, reverse-current blocking behavior)
- TI TPS22990 load switch class for 5 V rail switching (voltage-limited to low-voltage rails)
- Gate/logic helpers for switch control path:
  - TI SN74LVC1G07 open-drain buffer
  - Discrete transistor level shift remains viable for 9 V/12 V P-FET gate control

### Architecture Trade-off Summary

| Option | Advantages | Risks |
|---|---|---|
| RP2350B + TCPC/PHY (TUSB422/PTN5110 class) | Maximum firmware control, easier custom policy behavior per port | Highest firmware burden and validation effort |
| RP2350B + integrated PD controller (TPS25751 class) | Reduced firmware complexity, faster bring-up | Less low-level policy flexibility; depends on vendor tooling/config flow |
| Keep FUSB302/FUSB307 class | Familiar architecture and known direction | Still firmware-heavy and may not reduce complexity materially |

### Criteria-Based Screening (Preliminary)

Scoring is preliminary because DigiKey real-time stock and full parametric validation were not fully accessible in this environment.

| Candidate | Technical fit (E) | Protection fit (P) | Lifecycle/supply (L) | DigiKey fit (D) | Vendor preference (V) | Notes |
|---|---:|---:|---:|---:|---:|---|
| TI TPS25751 | 4.5 | 4.0 | 4.5 | 3.0 | 5.0 | Strong TI option, ACTIVE status, integrated approach |
| TI TUSB422 | 4.0 | 3.0 | 4.5 | 3.0 | 5.0 | Good TCPC path with RP2350 policy engine |
| NXP PTN5110 | 4.0 | 4.0 | 4.0 | 3.0 | 3.5 | Strong non-Chinese TCPC PHY option |
| onsemi FUSB307B | 3.5 | 3.5 | 3.0 | 2.5 | 5.0 | Candidate retained; needs direct datasheet detail pass |
| TI TPS25750 | 3.5 | 3.5 | 1.0 | 2.5 | 5.0 | NRND; only include for legacy comparison |

Confidence on screening:
- High: TI lifecycle status and top-level feature positioning from TI product pages
- Medium: NXP PTN5110 fit from NXP product page and datasheet references
- Low to medium: FUSB307B detail level (current extraction came from datasheet index mirror)

---

## Formula Section

### 1) Existing Project Score Formula

Using the established weighted score:

$$S_i = 0.40E_i + 0.20P_i + 0.15L_i + 0.15D_i + 0.10V_i$$

Where each term is scored 0 to 5.

Worked example for TPS25751:

$$S_{TPS25751} = 0.40(4.5)+0.20(4.0)+0.15(4.5)+0.15(3.0)+0.10(5.0) = 4.225$$

Units and assumptions:
- Dimensionless score
- Assumes equal score scaling across criteria
- Assumes DigiKey score is provisional until live supplier check

### 2) Firmware Complexity Estimate (relative)

Define normalized complexity index:

$$C_{fw} = N_{ports}\times K_{state}\times K_{integration}$$

Where:
- $N_{ports}$ = number of active ports
- $K_{state}$ = policy-state complexity factor
- $K_{integration}$ = integration factor (lower for highly integrated controllers)

Worked relative comparison at equal port count:
- TCPC/PHY path: higher $K_{state}$ and $K_{integration}$
- Integrated PD controller path: lower effective $C_{fw}$

This is a relative planning metric, not a timing benchmark.

---

## Recommendation

For this hypothetical RP2350B-only requirement:

1. Primary experimental branch: TI TPS25751-based single-port prototype.
- Reason: aligns with TI preference, ACTIVE lifecycle, likely fastest path to reduced firmware load.

2. Secondary experimental branch: TI TUSB422 with RP2350 policy engine.
- Reason: preserves full firmware control and can be compared against integrated-controller branch.

3. Keep NXP PTN5110 as a non-Chinese alternate TCPC PHY path.
- Reason: gives a credible fallback architecture if TI integrated flow does not fit.

4. Deprioritize TPS25750 for new design work due to NRND status.

5. For driver/protection baseline, carry TI TPS25983 in evaluation set for upstream rail protection and fault containment.

This recommendation is experimental only and should be converted to a final decision note only after prototype measurements and supplier validation.

---

## Source Links

- TI TPS25751: https://www.ti.com/product/TPS25751
- TI TPS25750 (NRND notice): https://www.ti.com/product/TPS25750
- TI TUSB422: https://www.ti.com/product/TUSB422
- TI TPS25983: https://www.ti.com/product/TPS25983
- NXP PTN5110: https://www.nxp.com/products/interfaces/usb-interfaces/usb-pd-tcpc-phy-ic:PTN5110
- onsemi FUSB307B datasheet index mirror: https://www.alldatasheet.com/datasheet-pdf/pdf/1082787/ONSEMI/FUSB307B.html
- Existing selection rubric and policy context: ./usb-pd-source-design.md

---

## Open Questions

1. Should v1 favor minimum firmware effort (integrated PD controller) or maximum policy flexibility (TCPC/PHY + RP2350)?
2. What is the acceptable per-port BOM cost increase for reducing firmware complexity?
3. Which candidate has acceptable DigiKey availability over the intended build horizon?
4. Do we require per-port independent policy customization that would force TCPC/PHY over integrated-controller flows?
5. Is a mixed architecture acceptable (integrated controller for most ports, TCPC/PHY for one experimental port)?
