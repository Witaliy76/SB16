# SB16

Autonomous ESP32-S3 DSP module firmware with I2S audio processing and a web flasher.

## Product scope

- DSP audio processing module.
- Protocol-based control and monitoring.
- SB16-only cumulative powered-on runtime limit: 1440 hours (60 days), persisted through the existing NVS mechanism.
- The runtime restriction is enforced by the module firmware, never by the universal remote.

## Documentation

- [SB16 Universal DSP Control Protocol v1.0 — draft](docs/PROTOCOL.md)

The protocol document is a design draft. Firmware implementation and hardware validation are tracked separately.
