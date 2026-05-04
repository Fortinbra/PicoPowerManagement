# Core Features & Requirements

## Working Assumptions (Current)

- Deployment context is homelab, not formal enterprise production
- Experimental changes are acceptable when documented and reversible
- Runtime target is .NET 10, with optional .NET 11 preview evaluation
- PCB communication is UART over GPIO; USB is intentionally unused
- UI must be fully operable by touch and must not require a keyboard
- Remote shutdown of managed nodes will use either NUT or SSH (decision pending)

## Feature: Power Status Monitoring

**Description**: Real-time display of power system status from PCB via UART

**UI Elements**:
- Voltage display (input, rails)
- Current draw (per rail or total)
- Temperature (board temp, any on-PCB sensors)
- Status indicators (green/yellow/red)

**Data Flow**:
```
PCB (UART) → Firmware Service → SignalR → Browser UI (auto-refresh)
```

**Update Frequency**: 1-2 updates per second (configurable)

**Requirements**:
- [ ] Design UART protocol for status queries
- [ ] Implement background UART reader service
- [ ] Create SignalR connection for real-time updates
- [ ] Build Blazor gauge/status components

---

## Feature: Device Shutdown Control

**Description**: Gracefully shut down managed devices (servers, Raspberry Pis, etc.)

**Trigger Mechanisms**:
1. **Button Press** (primary): One-click shutdown
2. **Scheduled**: Set shutdown for future time
3. **Condition-Based**: Auto-shutdown if power drops below threshold

**UI Elements**:
- Large, accessible shutdown button (requires confirmation)
- Confirmation dialog with countdown
- Device selection if multi-device support
- Status: "Shutting down...", "Shutdown complete"

**Hardware Integration**:
- Primary shutdown path for other nodes: NUT command or SSH command
- PCB integration path: UART over GPIO for board-level coordination

**Requirements**:
- [ ] Decide primary remote shutdown transport (NUT vs SSH)
- [ ] Implement NUT shutdown provider
- [ ] Implement SSH shutdown provider
- [ ] Define PCB coordination protocol over UART GPIO
- [ ] Create confirmation UI with safety timeout
- [ ] Add audit log for shutdown events

---

## Feature: Power System Statistics & Analytics

**Description**: Historical data, trends, and analytics about power consumption

**Data Tracked**:
- Peak/average power draw (daily, weekly)
- Uptime statistics
- Temperature trends
- Event log (shutdowns, alerts, anomalies)

**UI Elements**:
- Chart library (Chart.js or similar) for trends
- Statistics cards (peak, average, efficiency)
- Event timeline/log viewer
- Export data as CSV

**Storage**:
- Local SQLite database on Raspberry Pi
- Retention: 30-90 days rolling history

**Requirements**:
- [ ] Design statistics database schema
- [ ] Implement UART data logging service
- [ ] Create chart components for trends
- [ ] Add data export functionality
- [ ] Performance optimization for chart rendering

---

## Feature: System Alerts & Warnings

**Description**: Notify user of power anomalies, device issues, or configuration problems

**Alert Types**:
- **Critical**: Over-voltage, under-voltage, over-current
- **Warning**: High temperature, high power draw, approaching shutdown
- **Info**: Shutdown initiated, device online/offline status

**UI Elements**:
- Alert banner at top of dashboard
- Toast notifications for non-critical alerts
- Alert history log
- Alert configuration (enable/disable, thresholds)

**Requirements**:
- [ ] Design alert system architecture
- [ ] Implement threshold monitoring service
- [ ] Create alert UI components
- [ ] Add user notification preferences

---

## Feature: System Configuration & Settings

**Description**: Configure power management parameters and UI preferences

**Settings Categories**:
- **Power Settings**: Voltage thresholds, shutdown behavior, update frequency
- **Display Settings**: Brightness, rotation, font size
- **UI Preferences**: Color theme, alert sounds, auto-refresh
- **Network**: Wi-Fi (if applicable), local connection settings

**UI Elements**:
- Settings page with tabbed sections
- Save/revert functionality with confirmation

**Requirements**:
- [ ] Design settings schema (JSON or database)
- [ ] Implement settings persistence service
- [ ] Create settings UI with validation

---

## Feature: Responsive Dashboard Layout

**Description**: Touch-optimized dashboard for 800x480 Hyper Pixel display

**Primary View** (Default):
```
┌──────────────────────────────────────┐
│ ⚡ Power Status  [Clock]    [⚙️ Settings]│
├──────────────────────────────────────┤
│                                      │
│  ┌──────────┐    ┌──────────┐       │
│  │ Input V  │    │ Rail V   │       │
│  │ 12.4V    │    │  5.0V    │       │
│  └──────────┘    └──────────┘       │
│                                      │
│  ┌──────────┐    ┌──────────┐       │
│  │ Current  │    │ Temp     │       │
│  │ 2.3A     │    │ 52°C     │       │
│  └──────────┘    └──────────┘       │
│                                      │
├──────────────────────────────────────┤
│ [  Shutdown  ] [ Statistics ] [More] │
└──────────────────────────────────────┘
```

**Secondary Views**:
- Statistics (chart + summary)
- Settings (config options)
- Log (events, alerts)

**Navigation**:
- Tab-based or bottom navigation bar
- Touch-friendly, large hit targets (48+ px)
- No keyboard dependency for primary workflows

**Requirements**:
- [ ] Create responsive Blazor layout
- [ ] Implement navigation component
- [ ] Design mobile-first CSS
- [ ] Verify all core workflows are touch-only (no keyboard needed)
- [ ] Test on actual Hyper Pixel display

---

## Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| **Performance** | Page load < 2s, status updates < 500ms latency |
| **Responsiveness** | UI reaction to touch < 100ms |
| **Reliability** | Handle UART disconnections gracefully, auto-reconnect |
| **Accessibility** | High contrast, large fonts, clear labeling |
| **Security** | No sensitive data in logs, CORS configured for local network |
| **Maintainability** | Clear code structure, testable services, documented APIs |

---

## Implementation Priorities

1. **Phase 1** (MVP): Status monitoring + Shutdown control + Basic dashboard
2. **Phase 2**: Statistics & charting + Alerts + Settings
3. **Phase 3**: Advanced analytics + Data export + System administration UI
