[Русский](README.md) · **English**

# SB16

**ESP32-S3 N16R8 · Build 2238bb77 · 16 December 2026 · Witaliy76**

SB16 is a standalone stereo audio processor for sources with an I²S output. It processes the audio and sends it to an external DAC. Connect a computer to adjust tone and dynamics while listening. Once configured, the module runs on its own.

**I²S source → SB16 → PCM5102A → amplifier line input**

**[Install from your browser](https://witaliy76.github.io/SB16/?lang=en)** · [REV 7 GPIO connections](https://witaliy76.github.io/SB16/?lang=en#gpio)

For a first installation on an ESP32-S3 N16R8, open the installer in desktop Chrome or Edge. **A full installation erases settings and presets.**

[First installation ZIP](https://github.com/Witaliy76/SB16/releases/download/fw-2238bb77/SB16-N16R8-2238bb77-First-install.zip) · [Separate BIN files](https://github.com/Witaliy76/SB16/releases/download/fw-2238bb77/SB16-N16R8-2238bb77-Separate.zip) · [Windows controller only](https://github.com/Witaliy76/SB16remote/releases/latest/download/SB16remote-Windows-x64.zip)

Both firmware archives include the previous controller and Russian instructions. Download the standalone controller for language selection.

> **First installation erases DSP settings.** If your SB16 is already running, read the [application-only update instructions](docs/FLASHING.md) first. Use this method only with a compatible partition layout.

[Flashing guide](docs/FLASHING.md) · [Sound setup](docs/REMOTE.md) · [Full wiring diagram](docs/SB16-I2S-Source-REV7-en.png)

## What the controls do

| Block | What you hear |
| --- | --- |
| **Tone / EQ** | Six parametric bands let you tame a bass resonance or soften harsh vocals. Two shelves adjust the overall bass and treble. HPF cuts lows, LPF cuts highs, and Tilt shifts the balance from warmer to brighter. |
| **AGC** | Raises quiet passages and reins in loud ones, treating bass and treble separately. **Linked** keeps left and right together. **M/S** adjusts the common and difference signals independently, which can change stereo width. |
| **Multiband** | Controls dynamics in separate frequency bands. You can soften a heavy kick drum while keeping vocals up front. **Eco** uses three bands, **Normal** four and **HQ** six. |
| **Limiter** | Reduces short peaks before the output stage. **Ceiling** sets the limiter output limit. **Release** determines how quickly gain recovers. |
| **Normalization** | Gradually brings different sources to a target loudness in LUFS. Useful when switching between quiet and loud stations. |
| **Loudness** | Boosts bass and treble at low listening volumes to keep music sounding full. |
| **Night Mode** | Reduces the jump in volume between quiet speech and loud music or station jingles. |

## Getting started

1. Check your board. This build requires an **ESP32-S3 DevKit N16R8** with 16 MB flash and 8 MB Octal PSRAM.
2. [Flash the firmware](docs/FLASHING.md). Use **First-install** for a new board. Check partition compatibility before updating an existing SB16.
3. Disconnect power from all boards and wire them as shown below.
4. Turn the amplifier volume down, start playback and check the sound. Connect [SB16remote](docs/REMOTE.md) through the module’s native USB port to adjust settings.

## Wiring

![REV 7. The source supplies BCK and LRCK. Audio enters GPIO6 and leaves GPIO7 for the DAC DIN pin.](docs/SB16-I2S-Source-REV7-en.png)

**Use 3.3 V I²S logic.** Connect all three grounds. When powering SB16 over USB, leave its 5V pin unpowered. Follow the source and DAC manufacturers’ power instructions.

| Signal | Connection |
| --- | --- |
| Source BCK | Direct to DAC BCK, with a branch through R1 to SB16 GPIO4 |
| Source LRCK | Direct to DAC LCK, with a branch through R2 to SB16 GPIO5 |
| Source DOUT | Through R3 to SB16 GPIO6 only |
| SB16 GPIO7 | Through R4 to DAC DIN |
| SB16 GPIO15 | Through 680 Ω–1 kΩ to XSMT, with a 10 kΩ pull-down from XSMT to GND |

Use 33–100 Ω for each of R1–R4. Fit R1 and R2 only on the branches to the DSP. The GPIO numbers refer to SB16. Source pins depend on the source board and firmware.

If XSMT is tied directly to 3.3 V, disconnect that link before wiring GPIO15. For three-wire PCM5102A operation, connect SCK to GND and set FMT to LOW (Philips I²S). SCK and BCK are different pins.

## Troubleshooting

- **Connected but meters are idle.** Check playback, common ground, BCK, LRCK and DOUT → GPIO6. USB carries control messages. Audio travels over I²S.
- **Meters move but there is no sound.** Check Mute, volume, GPIO7 → DIN, XSMT and the amplifier line input.
- **Cannot connect.** Close the flasher and serial monitor. On dual-port boards use the native USB Serial/JTAG connector.

## Developers

[DFE protocol v1.0](https://github.com/Witaliy76/DFE_proto/blob/main/docs/PROTOCOL.md) · [SB16remote](https://github.com/Witaliy76/SB16remote)

Created by [Witaliy76](https://github.com/Witaliy76).

## License

[SB16 firmware](LICENSE) is for personal, non-commercial use only. Resale is prohibited. The bundled [SB16remote controller](https://github.com/Witaliy76/SB16remote/blob/main/LICENSE) is licensed separately under MIT.
