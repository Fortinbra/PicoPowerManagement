# Research & Framework Evaluation

## Overview

This document tracks research on the best UI framework and approach for a power management system on Raspberry Pi 5 with Pimoroni Hyper Pixel touch screen.

## Project Constraints (Current)

- Environment: homelab, not enterprise production
- Risk posture: experimental changes are acceptable when they improve learning or velocity
- Runtime target: .NET 10 preferred, .NET 11 preview allowed for early evaluation
- Hardware link to PCB: UART over GPIO (not USB)
- USB ports: currently planned as unused
- UX input model: touch-only UI, no keyboard required for normal operation
- Shutdown orchestration target: servers and other Raspberry Pi nodes via NUT or SSH (final choice pending)

## Target Hardware

- **Device**: Raspberry Pi 5
  - CPU: Broadcom BCM2712 (4x Arm Cortex-A76 @ 2.4GHz)
  - RAM: 4GB/8GB
  - GPU: VideoCore VII
  - Linux: Raspberry Pi OS (Debian-based)

- **Display**: Pimoroni Hyper Pixel
  - Resolution: 800x480 (landscape) or 480x800 (portrait)
  - Interface: MIPI DSI + I2C/SPI touch
  - Touch: Capacitive multi-touch
  - Size: 3.5" - 5.5" (varies by model)
  - Refresh: 60Hz

## .NET Framework Options for Raspberry Pi

### Option 1: Blazor Server
**Pros**:
- Full .NET runtime on server
- Rich component ecosystem
- Touch event handling built-in
- Direct hardware access (GPIO, UART)
- Easy WebSocket communication
- Development experience excellent

**Cons**:
- Requires ASP.NET runtime (larger footprint)
- Stateful connections (more memory)
- Slightly higher latency for user interactions

**Raspberry Pi Fit**: ✅ **RECOMMENDED**
- Fits within 4-8GB memory constraints
- Proven on ARM64 Raspberry Pi 4/5
- Community support strong
- Perfect for real-time monitoring (WebSocket updates)

### Option 2: Blazor WebAssembly
**Pros**:
- No server-side runtime required
- All UI logic runs in browser
- Reduced backend resource usage

**Cons**:
- Larger WASM bundle
- .NET runtime must download to browser
- UART communication requires proxy/bridge
- Touch performance may suffer on limited GPU

**Raspberry Pi Fit**: ⚠️ **POSSIBLE** but not ideal
- Possible but overkill for single-user local device
- Adds complexity for hardware communication

### Option 3: MAUI (Multi-platform App UI)
**Pros**:
- Native-like performance
- Direct OS integration
- Excellent touch handling

**Cons**:
- ARM64 Linux support is new/experimental
- GTK+ backend on Linux requires additional runtime
- No official Microsoft support for Raspberry Pi
- Community resources sparse

**Raspberry Pi Fit**: ❌ **NOT RECOMMENDED** (yet)
- Too experimental for production
- Community adoption low on ARM Linux
- Complex deployment pipeline

### Option 4: GTK# / Mono
**Pros**:
- Native Linux desktop integration
- Lightweight
- Well-tested on ARM

**Cons**:
- Old technology stack
- Limited touch support
- Poor modern UI capabilities

**Raspberry Pi Fit**: ❌ **NOT RECOMMENDED**
- Legacy solution

## Recommendation: Blazor Server

**Decision**: Use **Blazor Server** with ASP.NET Core

**Runtime Track**: Start on .NET 10; evaluate .NET 11 preview in parallel branches when useful

**Rationale**:
1. Best balance of developer productivity and hardware fit
2. Strong community on ARM64 Linux
3. Perfect for real-time hardware monitoring (UART updates via WebSocket)
4. Touch event handling well-established
5. Can build responsive, mobile-first UI with Blazor components
6. Easy to integrate UART communication service

**Architecture**:
```
┌─────────────────────────────────────────┐
│  Hyper Pixel Touch Screen (800x480)     │
│  ← Browser (Chromium/Firefox)           │
└──────────────┬──────────────────────────┘
               │ WebSocket (localhost)
               ↓
┌─────────────────────────────────────────┐
│  ASP.NET Core + Blazor Server           │
│  ┌─────────────────────────────────────┐│
│  │ Services                            ││
│  │ - UART Communication (firmware)     ││
│  │ - Device Shutdown Logic             ││
│  │ - Statistics/Monitoring             ││
│  └─────────────────────────────────────┘│
└──────────────┬──────────────────────────┘
               │
        ┌──────┴─────────┐
        ↓                ↓
    /dev/serial0    Network/GPIO
    (PCB UART)      (NUT/SSH + optional signals)
```

## Next Steps

1. Create Hyper Pixel display configuration guide
2. Define Blazor component structure for touch UI
3. Design UART communication protocol/service
4. Setup responsive layout for touch (no hover, larger targets)
5. Performance testing plan

## References

- [Blazor on ARM64 Linux](https://learn.microsoft.com/en-us/aspnet/core/blazor/)
- [Pimoroni Hyper Pixel Setup](https://github.com/pimoroni/hyperpixel4)
- [Raspberry Pi 5 Specs](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Touch Event Handling in Blazor](https://learn.microsoft.com/en-us/aspnet/core/blazor/forms-and-input#touch-events)
