# Hardware profile

## Android head units

| Target | Role | Hardware and display | What was checked |
| --- | --- | --- | --- |
| YT9216CJ | Original in-car deck | XYAuto/AC8227L family, Android 8.1 (API 27), 1024×600 landscape | Launcher, themes, navigation, media, and settings across several app versions |
| F9212B | Newer bench deck | AC8227L family, Android 8.1 (API 27), 1024×600 landscape | Selected app and settings flows on the physical deck |

The 800×480 layouts have also been tested in software. Radio, Bluetooth, and other factory integrations depend on the individual deck.

## Current OBDESP

See the [OBDESP build guide](OBDESP-BUILD.md) for the parts, pin connections, and bench checks.

| Component | Current role |
| --- | --- |
| ESP32-S3 N16R8 | USB bridge, local web UI, settings, OTA, lighting, chime, and application control |
| Memory | 16 MB flash and 8 MB PSRAM board class |
| Vehicle transceiver | SN65HVD230-class classic-CAN interface |
| Deck link | Wired USB using native CDC or the board's CH340 UART path |
| Network | Saved 2.4 GHz Wi-Fi client, fallback access point, local mDNS, and authenticated local OTA |
| Current bus coverage | Classic CAN with 11-bit or 29-bit identifiers at 250 or 500 kbit/s |

## Lighting and accessory audio

The documented setup has 24 WS2811 footwell pixels, split evenly across both sides, and a 46-pixel WS2812B RPM and shift bar. The app lets each output use its own pixel count from 1 to 60. The optional chime uses a MAX98357A I²S amplifier and a dedicated 4 Ω, 3 W speaker. The ESP gets power from the deck's USB port, and the lights and amp use separate regulated accessory power.

## Compact V2 concept

The next adapter is still on the drawing board. The concept explores a smaller two-controller design, dual CAN/CAN-FD interfaces, motion sensing, and room for older vehicle protocols. PCB layout, working firmware, and physical protocol tests are still ahead.
