# Development Roadmap

## Current Guardrails

- Homelab-first project: fast iteration is preferred over enterprise release gates
- Runtime target: .NET 10, with optional .NET 11 preview tracks
- PCB link: UART over GPIO only (USB unused)
- UX rule: touch-only workflows, no keyboard required
- Remote shutdown path: NUT or SSH (to be selected during MVP)
- Documentation rule: always create a research document in software/docs/research for technical investigations and decision analysis

## Phase 1: MVP (Weeks 1-4)

**Goal**: Get power status monitoring and shutdown working

### Week 1: Project Setup & Infrastructure
- [ ] Initialize Blazor Server project structure
- [ ] Pin SDK/runtime baseline (.NET 10) and optional .NET 11 preview branch
- [ ] Set up UART-over-GPIO communication service
- [ ] Configure SQLite database
- [ ] Create basic dashboard layout
- [ ] Research/confirm Hyper Pixel display setup

### Week 2: UART Communication & Monitoring
- [ ] Implement UartCommunicationService
- [ ] Implement PowerMonitoringService (polling loop)
- [ ] Create status data model & parsing
- [ ] Add error handling & reconnection logic
- [ ] Test UART communication with PCB

### Week 3: Basic UI & Real-time Updates
- [ ] Create Dashboard.razor with status display
- [ ] Implement SignalR hub for real-time updates
- [ ] Design touch-friendly status cards
- [ ] Add basic styling for Hyper Pixel
- [ ] Manual testing on desktop browser

### Week 4: Shutdown & Polish
- [ ] Implement ShutdownService
- [ ] Choose and implement primary remote shutdown provider (NUT or SSH)
- [ ] Implement provider abstraction for mixed NUT/SSH downstream nodes
- [ ] Create shutdown confirmation dialog
- [ ] Add event logging to database
- [ ] Test on actual Raspberry Pi 5 + Hyper Pixel
- [ ] Performance optimization (memory, CPU usage)

**MVP Deliverable**: Dashboard showing live power metrics + functional shutdown button

---

## Phase 2: Statistics & Alerts (Weeks 5-8)

**Goal**: Add historical data tracking and alert system

### Week 5: Data Persistence
- [ ] Design statistics database schema
- [ ] Implement StatisticsService (write/query)
- [ ] Create background job to store metrics
- [ ] Add data cleanup (30-day retention)
- [ ] Implement export to CSV

### Week 6: Charting & Visualization
- [ ] Select chart library (Chart.js recommended)
- [ ] Create Statistics.razor page
- [ ] Implement trend charts (voltage, current, temp)
- [ ] Add summary statistics (peak, average)
- [ ] Optimize chart rendering for touch

### Week 7: Alert System
- [ ] Implement AlertService (threshold monitoring)
- [ ] Design alert types (critical, warning, info)
- [ ] Create Alerts.razor page
- [ ] Add alert notifications (UI toast)
- [ ] Implement alert configuration

### Week 8: Testing & Refinement
- [ ] Integration testing (all services together)
- [ ] Performance testing on Raspberry Pi 5
- [ ] UI/UX testing on Hyper Pixel
- [ ] Bug fixes and optimization

**Phase 2 Deliverable**: Full dashboard with trends, alerts, and historical data

---

## Phase 3: Settings & Admin UI (Weeks 9-10)

**Goal**: Add configuration and system administration

### Week 9: Settings System
- [ ] Design settings schema
- [ ] Implement SettingsService
- [ ] Create Settings.razor page
- [ ] Add threshold configuration (voltage, current, temp)
- [ ] Add display preferences (brightness, orientation)

### Week 10: Admin Features
- [ ] Implement system info view (uptime, logs)
- [ ] Add factory reset functionality
- [ ] Create firmware update mechanism (if applicable)
- [ ] Add user documentation
- [ ] Final deployment preparation

**Phase 3 Deliverable**: Fully functional power management UI with configuration

---

## Beyond MVP

### Future Enhancements (Not in initial scope)
- [ ] Multi-device support (multiple power systems)
- [ ] REST API for external integration
- [ ] Mobile companion app (remote monitoring)
- [ ] Cloud data sync & remote access
- [ ] ML-based anomaly detection
- [ ] Advanced reporting & analytics

---

## Testing & Deployment Strategy

### Testing Milestones
- **Week 2**: UART communication verified with PCB
- **Week 4**: MVP functional on Raspberry Pi 5 + Hyper Pixel
- **Week 8**: All features working with real hardware
- **Week 10**: Production-ready, documented

### Deployment Steps
1. Publish self-contained .NET 10 app for ARM64 (or .NET 11 preview test build)
2. Set up systemd service for auto-start
3. Configure browser to launch in kiosk mode
4. Create deployment script for easy installation
5. Write installation guide for users

### Performance Targets to Validate
- Memory usage < 200MB
- CPU idle < 5%, active < 20%
- Update latency < 500ms
- Touch responsiveness < 100ms

---

## Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| UART communication issues | Early testing, fallback to simulation mode |
| Hyper Pixel driver issues | Test on clean Raspberry Pi OS install |
| Performance on Raspberry Pi 5 | Profile early, optimize rendering |
| Touch accuracy problems | Implement calibration tool in settings |
| Data loss on power failure | Implement graceful shutdown handler |
| Browser compatibility | Test on Chromium and Firefox |

---

## Team Coordination

- **Hardware/PCB**: Finalize UART protocol in Week 1
- **Firmware**: Provide UART test firmware by Week 2
- **QA**: Prepare test plan by Week 4
- **DevOps**: Prepare deployment scripts by Week 9

---

**Last Updated**: [Today]
**Next Review**: End of Week 2
