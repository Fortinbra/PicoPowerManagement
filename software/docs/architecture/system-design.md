# Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  Hyper Pixel Display (800x480)              │
│           ┌─────────────────────────────────────┐          │
│           │  Blazor Server UI (Browser)         │          │
│           │  - Dashboard                        │          │
│           │  - Statistics                       │          │
│           │  - Settings                         │          │
│           │  - Alerts                           │          │
│           └──────────────┬──────────────────────┘          │
└────────────────────────┬─────────────────────────────────────┘
                         │ WebSocket (localhost:5000)
                         ↓
┌─────────────────────────────────────────────────────────────┐
│     ASP.NET Core on .NET 10 / .NET 11 preview (Pi 5)        │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Blazor Server Hub                                   │  │
│  │ - Manages client connections                        │  │
│  │ - Broadcasts updates to all connected clients      │  │
│  └─────────────────────────────────────────────────────┘  │
│                         ↕                                   │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Services Layer                                      │  │
│  ├─────────────────────────────────────────────────────┤  │
│  │ • UartCommunicationService                         │  │
│  │   - Reads/writes to /dev/ttyUSB0                   │  │
│  │   - Parses PCB responses                           │  │
│  │   - Handles connection lifecycle                   │  │
│  │                                                     │  │
│  │ • PowerMonitoringService                           │  │
│  │   - Polls UART at intervals                        │  │
│  │   - Processes status data                          │  │
│  │   - Triggers alerts                                │  │
│  │                                                     │  │
│  │ • ShutdownService                                  │  │
│  │   - Triggers node shutdown via NUT or SSH          │  │
│  │   - Coordinates PCB state via UART over GPIO       │  │
│  │                                                     │  │
│  │ • StatisticsService                                │  │
│  │   - Stores historical data (SQLite)                │  │
│  │   - Calculates trends & averages                   │  │
│  │   - Generates exports                              │  │
│  │                                                     │  │
│  │ • SettingsService                                  │  │
│  │   - Manages configuration (JSON/DB)                │  │
│  │   - Validates settings changes                     │  │
│  │                                                     │  │
│  │ • AlertService                                     │  │
│  │   - Monitors thresholds                            │  │
│  │   - Creates/clears alerts                          │  │
│  └─────────────────────────────────────────────────────┘  │
│                         ↕                                   │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Data Layer                                          │  │
│  ├─────────────────────────────────────────────────────┤  │
│  │ • SQLite Database                                   │  │
│  │   - Statistics (voltage, current, temp history)    │  │
│  │   - Event log                                       │  │
│  │   - Settings & configuration                       │  │
│  │   - Schema: statistics.db (in app directory)       │  │
│  └─────────────────────────────────────────────────────┘  │
└────────────┬──────────────────────────────────────────────┬┘
             │                                              │
    /dev/serial0                                  Network + GPIO
    (PCB UART over GPIO)                          (NUT/SSH + optional signal)
             ↓                                              ↓
┌────────────────────────────────────┐   ┌────────────────────────┐
│  Power Management PCB (Pico)       │   │  Controlled Devices    │
│  - Firmware                         │   │  - Servers             │
│  - Voltage/Current/Temp sensors    │   │  - Raspberry Pis       │
│  - Power distribution               │   │  - etc.                │
└────────────────────────────────────┘   └────────────────────────┘
```

## Component Breakdown

### 1. Presentation Layer (Blazor)

**Location**: `software/src/PicoPowerManagement.Client/`

**Components**:
- `Pages/Dashboard.razor` - Main monitoring view
- `Pages/Statistics.razor` - Charts and trends
- `Pages/Settings.razor` - Configuration UI
- `Pages/Alerts.razor` - Alert history and management
- `Components/StatusCard.razor` - Reusable status display
- `Components/Gauge.razor` - Visual power metrics
- `Shared/MainLayout.razor` - Touch-optimized layout

**Features**:
- SignalR for real-time updates
- Touch-friendly controls (48+ px)
- Responsive CSS (mobile-first)
- No hover states (touch device)

### 2. Application Layer (Services)

**Location**: `software/src/PicoPowerManagement.Api/Services/`

**Core Services**:

#### UartCommunicationService
- Manages serial port connection to PCB
- Protocol: TBD (binary or text-based)
- Handles connection/disconnection
- Error recovery and reconnection logic

#### PowerMonitoringService
- Periodically queries UART for status
- Parses and validates response data
- Emits updates via SignalR hub
- Triggers alerts on anomalies

#### ShutdownService
- Sends shutdown actions to managed nodes (NUT or SSH provider)
- Coordinates board-level behavior through UART over GPIO
- Waits for confirmation and records result
- Logs shutdown event
- Updates UI status

#### StatisticsService
- Stores power metrics in SQLite
- Calculates rolling averages and peaks
- Generates export data
- Cleans old data (30-90 day retention)

#### SettingsService
- CRUD for configuration
- Validates threshold values
- Notifies services of changes
- Persists to JSON/database

#### AlertService
- Monitors thresholds in real-time
- Creates/resolves alerts
- Sends notifications
- Maintains alert history

### 3. Data Layer

**Database**: SQLite (local file on Raspberry Pi)

**Schema**:
```sql
-- Statistics table
CREATE TABLE statistics (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    input_voltage REAL,
    rail_voltage REAL,
    current_draw REAL,
    temperature REAL
);

-- Events table
CREATE TABLE events (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    event_type TEXT,
    description TEXT,
    severity TEXT -- 'info', 'warning', 'critical'
);

-- Settings table
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Communication Protocol (UART)

**Connection**:
- Device: `/dev/serial0` (UART over GPIO, typical)
- Baud rate: 115200 (or TBD with firmware team)
- Data bits: 8
- Stop bits: 1
- No parity

**Protocol Design** (TBD with firmware):
```
Command format:
[START_BYTE][COMMAND_ID][DATA...][CHECKSUM]

Response format:
[START_BYTE][COMMAND_ID][STATUS][DATA...][CHECKSUM]

Example (reading status):
Command:  0xFF 0x01 0x00 0xFE
Response: 0xFF 0x01 0x00 [V_in, V_rail, I, Temp] 0xXX

Example (shutdown):
Command:  0xFF 0x02 0x00 0xFD
Response: 0xFF 0x02 0x01 0xXX (success) or 0xFF 0x02 0x00 0xXX (failure)
```

## Development Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | .NET | 10.0 or 11.0-preview |
| Framework | ASP.NET Core + Blazor Server | Latest |
| Database | SQLite | 3.x |
| Package Manager | NuGet | Latest |
| Build Tool | dotnet CLI | 10.0+ |
| Target OS | Raspberry Pi OS (ARM64) | Bookworm+ |

## Deployment

**Target**:
- Raspberry Pi 5 (4GB+ RAM recommended)
- Raspberry Pi OS (64-bit)
- Hyper Pixel 4 or 5

**Deployment Method** (TBD):
1. Publish self-contained .NET app
2. Set to start on boot (systemd service)
3. Auto-launch browser in full-screen kiosk mode
4. Run on localhost, access via browser

## Security Considerations

- **Local Network Only**: No external exposure (firewall)
- **No Authentication** (initially): Assumes local/trusted network
- **CORS**: Restrict to localhost
- **Secrets**: Store API keys in environment variables (systemd)
- **Audit Log**: Track all shutdown events

## Operational Posture

- Primary target is homelab operation, not enterprise compliance
- Experimental runtime and feature changes are acceptable with rollback notes
- Prefer fast iteration with clear change logs over strict release gating

## Performance & Resource Targets

| Metric | Target |
|--------|--------|
| Memory Usage | < 200MB (Blazor + data) |
| CPU Usage (idle) | < 5% |
| Update Latency | < 500ms (UART to UI) |
| Page Load Time | < 2 seconds |
| UART Poll Interval | 500ms - 1s (tunable) |
| Database Retention | 30-90 days rolling |

## Testing Strategy

- Unit tests for services (xUnit)
- Integration tests for UART communication
- Performance testing on Raspberry Pi 5
- UI testing on actual Hyper Pixel display
- Load testing (concurrent status updates)

## Future Enhancements

- Multi-device support (manage multiple power systems)
- Remote access (VPN or cloud bridge)
- Mobile companion app
- Data sync to cloud storage
- ML-based anomaly detection
- REST API for external integration

## Related Research

- NUT vs SSH downstream management analysis: ../research/nut-vs-ssh-downstream-management.md
