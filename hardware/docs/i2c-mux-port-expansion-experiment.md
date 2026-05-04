# Experimental Research: I2C Mux for Port Expansion Beyond 8 FUSB302 Devices

## Date
2026-05-02

## Purpose
Evaluate an experimental architecture using an I2C bus mux/switch to exceed the current 8-device FUSB302 address ceiling. This is not a final decision record.

---

## Inputs and Constraints

| Parameter | Value |
|---|---|
| Current PD controller per port | 1 x FUSB302MPX |
| FUSB302 usable addresses per I2C segment | 4 (0x22 to 0x25) |
| RP2350B hardware I2C controllers | 2 |
| Current max without mux | 8 ports (2 buses x 4 addresses) |
| Desired direction | Explore >8 ports |
| Vendor preference | TI preferred, non-Chinese preferred where practical |
| Supplier preference | DigiKey preferred |

---

## Findings

### Baseline Limitation

Without I2C muxing, max ports from addressing only:

$$N_{ports,max,nomux} = N_{i2c,buses} \times N_{addr,FUSB} = 2 \times 4 = 8$$

This matches the current architecture limit.

### Experimental Option

Add one 8-channel I2C switch per upstream controller (example: TI TCA9548A).

Relevant properties from vendor documentation:
- 8 downstream channels per mux
- 400 kHz support
- Reset pin to recover from stuck bus
- Multiple mux addresses available (up to 8 muxes on one upstream bus)

### Address Scaling with a Mux

Because each downstream channel is electrically isolated, the same FUSB302 addresses can be reused on each channel.

For one upstream I2C controller:

$$N_{ports,per\_root\_bus} = N_{mux,channels} \times N_{addr,FUSB} = 8 \times 4 = 32$$

For two RP2350 I2C controllers:

$$N_{ports,max,mux\_only} = 2 \times 32 = 64$$

### Practical Boundaries (Important)

I2C muxing only removes the address bottleneck. It does not remove:
- GPIO scaling constraints (interrupt and enable lines per port)
- Power delivery scaling limits
- PCB routing density and connector spacing
- Firmware complexity and scheduling overhead

In the current control model, GPIO remains the next bottleneck before 64 ports is realistic.

### Firmware/Control Trade-offs

Pros:
- Reuses existing FUSB302 address map per channel
- Better fault containment for stuck I2C branches
- Keeps preferred TI path available (TCA9548A)

Cons:
- Requires explicit channel select before every transaction
- Adds firmware state and latency
- Requires robust interrupt strategy (shared OR tree, GPIO expanders, or polling fallback)

---

## Formula Section

### 1) Effective I2C Transaction Time with Mux Switching

Let:
- $t_{sel}$ = channel select transaction time
- $t_{xfer}$ = target device transaction time
- $n$ = number of transactions

Then:

$$t_{total} \approx n(t_{sel}+t_{xfer})$$

Worked example:
- Assume $t_{sel}=120\ \mu s$
- Assume $t_{xfer}=220\ \mu s$
- For $n=10$ operations in a service cycle:

$$t_{total} \approx 10(120+220)\ \mu s = 3400\ \mu s = 3.4\ ms$$

Interpretation: overhead is measurable but generally acceptable for USB PD policy loops at this scale, assuming interrupt-driven event handling.

### 2) Port Count by Combined Constraints

Let:
- $N_{addr}$ = address-limited max ports
- $N_{gpio}$ = GPIO-limited max ports
- $N_{power}$ = power-limited max ports

System ceiling:

$$N_{ports,max} = \min(N_{addr}, N_{gpio}, N_{power})$$

Muxing increases $N_{addr}$ significantly, but final capacity is still bounded by GPIO and power.

Assumption: existing per-port signal model remains unchanged.

---

## Recommendation

For this project phase, treat I2C muxing as an expansion experiment and not as baseline v1 architecture.

Recommended next step:
1. Build a firmware proof-of-concept for one TI TCA9548A + 4 FUSB302 devices reusing the same addresses on two channels.
2. Measure channel-switch overhead and fault recovery behavior.
3. In parallel, define a GPIO scaling plan (interrupt aggregation and enable-line expansion), because muxing alone will not unlock high port counts.

Decision guidance:
- If measurements are stable and firmware complexity remains manageable, keep muxing as a v2 expansion path.
- Keep v1 production design at 6 populated ports, 8 footprint-ready ports, without making mux a hard dependency.

---

## Source Links

- TI TCA9548A product page and datasheet: https://www.ti.com/product/TCA9548A
- NXP PCA9548A product page and datasheet links: https://www.nxp.com/products/interfaces/ic-spi-i3c-interface-devices/ic-multiplexers-switches/eight-channel-ic-bus-switch-with-reset:PCA9548A
- Existing project architecture note: ./usb-pd-source-design.md
- Existing module/BOM note: ./modular-bom-architecture.md

---

## Open Questions

1. Should mux channels be allocated one port per channel (maximum isolation) or grouped ports per channel (fewer channels, simpler scan loops)?
2. What interrupt architecture is preferred with muxing: discrete GPIOs, wired-OR per channel, or GPIO expander?
3. Is the acceptable PD control-loop latency budget under heavy attach/detach events documented yet?
4. Would a TI I2C GPIO expander be preferred alongside muxing to preserve RP2350B pin headroom?
5. At what target port count does mux complexity become justified versus moving to a different PD controller topology?
