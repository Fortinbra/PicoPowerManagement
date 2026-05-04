# UART Communication Protocol

**Status**: To be finalized with firmware team

## Protocol Overview

Communication between the .NET UI (Raspberry Pi) and the Power Management PCB (Pico) will occur via UART over GPIO.

Current operational note: USB ports are planned as unused for this system.

### Physical Connection
- **GPIO UART Pins**: Raspberry Pi UART TX/RX connected to PCB UART RX/TX
- **Linux Device**: `/dev/serial0` (check with `ls /dev/serial*`)
- **Baud Rate**: TBD (recommend 115200)
- **Data Format**: 8N1 (8 bits, no parity, 1 stop bit)

### Message Structure

**Command Frame** (Host → PCB):
```
┌──────┬──────┬─────────┬──────────────┬──────────┐
│Start │ Cmd  │  Seq#   │  Data Len    │  Data    │ [Checksum]
│ 0xFF │ 0x00 │ 0x01    │  0x00        │  ...     │ 0xXX
│ 1B   │ 1B   │ 1B      │  1B          │  n bytes │ 1B
└──────┴──────┴─────────┴──────────────┴──────────┘
```

**Response Frame** (PCB → Host):
```
┌──────┬──────┬─────────┬─────────┬──────────────┬──────────┐
│Start │ Cmd  │  Seq#   │ Status  │  Data Len    │  Data    │ [Checksum]
│ 0xFF │ 0x00 │ 0x01    │  0x00   │  0x0C        │  ...     │ 0xXX
│ 1B   │ 1B   │ 1B      │ 1B      │  1B          │  n bytes │ 1B
└──────┴──────┴─────────┴─────────┴──────────────┴──────────┘
```

### Commands (To be defined with firmware)

**Suggested Command Set**:

| ID | Name | Request Data | Response Data | Purpose |
|----|----|--------------|---------------|---------|
| 0x01 | GET_STATUS | None | Voltage, Current, Temp | Read live power metrics |
| 0x02 | SHUTDOWN | Device mask | ACK/NAK | Trigger device shutdown |
| 0x03 | GET_CONFIG | None | Config blob | Read PCB configuration |
| 0x04 | SET_CONFIG | Config blob | ACK/NAK | Write configuration |
| 0x05 | PING | None | Pong | Heartbeat / connection check |
| 0x06 | GET_ERROR | None | Error code | Read last error |
| 0x07 | CLEAR_ERROR | None | ACK/NAK | Clear error status |

### Status Codes

```
0x00 = Success
0x01 = Invalid command
0x02 = Invalid data
0x03 = Device busy
0x04 = Checksum error
0x05 = Timeout
0xFF = Unknown error
```

### Checksum Algorithm

Simple XOR of all bytes (excluding checksum byte itself):
```
Checksum = XOR(byte[0] ^ byte[1] ^ ... ^ byte[n-1])
```

### Example Transactions

**Transaction 1: Get Status**
```
Host sends:  0xFF 0x01 0x00 0x00 0xFE
Pico sends:  0xFF 0x01 0x00 0x00 0x0C 
             0x0C 0x30 0x05 0x00 0x02 0x34 0x00 0x00 0x34 0x00 0x00 0x0D
             [12 bytes of data: V_in, V_rail, I, Temp, etc.]
             0x?? [checksum]

Data breakdown (example):
  Voltage IN:     0x0C30 = 3120 (12.5V in units of 1/250V)
  Voltage RAIL5:  0x0500 = 1280 (5.0V in units of 1/256V)
  Current:        0x0234 = 564 (2.25A in units of 0.004A)
  Temperature:    0x34   = 52°C
  [other status bytes...]
```

**Transaction 2: Shutdown**
```
Host sends:  0xFF 0x02 0x01 0x01 0x01 0xFB
             [Cmd: 0x02 = SHUTDOWN, Data: 0x01 = Device 1]

Pico sends:  0xFF 0x02 0x01 0x00 0x00 0xFD
             [Status: 0x00 = Success, Data: None]
```

## Implementation Notes

### Host (Raspberry Pi) Side
- Use `System.IO.Ports.SerialPort` in C# / .NET
- Enable UART in Raspberry Pi OS and ensure serial console is disabled on the same UART
- Implement timeout handling (1-2s per transaction)
- Queue commands if multiple in flight
- Validate checksums on all responses
- Log all transactions for debugging

### PCB (Firmware) Side
- Interrupt-driven UART receiver
- Validate command format before processing
- Calculate and append checksum
- Timeout on incomplete frames (5s)
- Implement error recovery (reset on bad checksum)

## Future Enhancements
- ACK/NAK for reliable delivery
- Fragmentation for large data transfers
- Streaming status updates (push from PCB)
- Encrypted communication (if remote access added)

---

**Next Step**: Coordinate with firmware team to finalize command set and data formats
