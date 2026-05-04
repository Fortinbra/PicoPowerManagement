# Hyper Pixel Display Setup & Optimization

## Physical Setup

### Mounting Options
- Direct DSI connection to Raspberry Pi 5
- Flex cable organization important for compact builds
- Recommended mounting: landscape (800x480 primary orientation)

### Display Configuration

File: `/boot/firmware/config.txt` (on Raspberry Pi OS)

```ini
# Pimoroni Hyper Pixel specific settings
dtoverlay=hyperpixel4

# Touch calibration if needed
dtoverlay=hyperpixel4-ips,rotate=0
# or 90/180/270 for different orientations
```

## UI Optimization for Touch

### Resolution Constraints

**800x480 Landscape** (Recommended)
- Suitable for dashboard-style layout
- Comfortable for horizontal scrolling
- Two-column layouts possible

**Responsive Breakpoints** (CSS):
```css
/* Mobile/Touch (default) */
@media (max-width: 600px) { /* Small landscape or rotated */ }
@media (min-width: 600px) { /* 800x480 landscape */ }
@media (min-width: 1200px) { /* Not applicable - unnecessary */ }
```

### Touch-Friendly Design

**Button Sizing**:
- Minimum touch target: 44x44 pixels (Android standard)
- Recommended: 48-56 pixels for safety margins
- Spacing between targets: minimum 8 pixels

**Typography**:
- Base font size: 14-16px (readable at arm's length)
- Headings: 20-24px
- Avoid fonts under 12px on this screen size

**Layout Pattern** (Primary):
```
┌─────────────────────────────────────┐
│  Status Header (Power, Temps)       │  ← 60px
├─────────────────────────────────────┤
│                                     │
│  Main Content Area                  │  ← scrollable, 300px
│  (Stats, Graphs, Alerts)            │
│                                     │
├─────────────────────────────────────┤
│  Action Buttons (Primary, Secondary)│  ← 60px
│  [Shutdown] [Status] [Settings]     │
└─────────────────────────────────────┘
```

### Performance Considerations

**Browser Selection**:
- **Chromium**: Recommended, best performance on Pi
- **Firefox**: Works but slightly slower
- **Webkit2GTK**: Lightweight alternative

**Rendering Performance**:
- Avoid constant animations (battery drain)
- Use CSS transforms instead of layout thrashing
- Limit active WebSocket updates to 1-2 per second
- Disable hardware acceleration if causing tearing

## Hyper Pixel-Specific Issues & Mitigations

| Issue | Symptom | Solution |
|-------|---------|----------|
| Touch calibration drift | Touches off-target | Use `libinput` calibration or Hyper Pixel calibration tool |
| Landscape/portrait switches | Layout breaks | Use CSS media queries, test both orientations |
| Display blanking | Screen goes black | Disable screensaver, configure DPMS in Blazor app |
| CPU thermal stress | UI lag during heavy updates | Throttle update frequency, monitor temps via API |

## Recommended Display Settings in Blazor

```csharp
// Services/HyperPixelService.cs
public class HyperPixelService
{
    // Disable screensaver/DPMS
    public async Task DisableScreenSaver()
    {
        // xset s off (via ProcessHelper)
    }
    
    // Get screen rotation
    public ScreenOrientation GetOrientation()
    {
        // Read from /sys/class/graphics/fb0/
    }
    
    // Brightness control
    public async Task SetBrightness(int percent)
    {
        // Write to /sys/class/backlight/
    }
}
```

## References
- [Pimoroni Hyper Pixel Install](https://github.com/pimoroni/hyperpixel4-installer)
- [Libinput Touch Calibration](https://wayland.freedesktop.org/libinput/doc/latest/absolute_axes.html)
- [Raspberry Pi Display Overlays](https://www.raspberrypi.com/documentation/computers/device-tree.html)
