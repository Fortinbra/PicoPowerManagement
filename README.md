# Pico Power Management

A complete power management solution for Raspberry Pi Pico, featuring an integrated PCB design, firmware, and web-based UI.

## Project Structure

This is a monorepo containing three main components:

### `hardware/`
KiCad PCB design for the Pico Power Management board. Contains schematics, layouts, gerber files, and component libraries.

### `firmware/`
Pico SDK C/C++ firmware for the Pico microcontroller. Handles power management logic and communication with the main system.

### `software/`
.NET web-based user interface running on a Raspberry Pi. Provides monitoring and control interface for the power management system.

## Getting Started

Refer to the README in each subdirectory for specific setup instructions:

- [Hardware Setup](./hardware/README.md)
- [Firmware Setup](./firmware/README.md)
- [Software Setup](./software/README.md)

## License

See [LICENSE](./LICENSE) file for details.