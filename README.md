# Overdrive OS + OBDESP

Overdrive started with a simple goal: make an inexpensive Android head unit feel like it belongs in the car. The project pairs a full-screen Android dash with a wired ESP32-S3 adapter for live vehicle data, diagnostics, lighting, and welcome chimes.

> [!WARNING]
> **Build and use at your own risk.** These build notes are provided as is, without warranty. To the extent permitted by law, the author is not liable for damage to your vehicle, head unit, adapter, or other equipment, or for data loss resulting from building, installing, modifying, or using this project.
>
> Check the pinout and power ratings for your exact hardware. Bench-test the adapter before connecting it to a vehicle.

![Overdrive OS dashboard showing simulated vehicle readings](06-overdrive-os.png)

| Start here | What you'll find |
| --- | --- |
| [Build the OBDESP adapter](OBDESP-BUILD.md) | Parts, wiring, power, CAN termination, and bench checks for the ESP32-S3 hardware. |
| [Vehicle compatibility](VEHICLE-COMPATIBILITY.md) | What worked in a 2008 Mercedes-Benz B200 Turbo (W245), plus supported protocols and limits for other vehicles. |
| [Dashboard gallery](THEMES.md) | The theme catalog, seven animations, and Custom Garage previews. |
| [Overdrive build overview](OVERDRIVE.md) | The head unit, the adapter, and how they work together. |
| [Hardware specs](HARDWARE.md) | The head units, CAN interface, lighting, and chime hardware. |
| [Feature tour](FEATURES.md) | Live telemetry, diagnostics, media, alerts, and theme controls. |

The files here are build notes and reviewed media. The Overdrive app and firmware source, install packages, and private vehicle data stay in the development workspace.
