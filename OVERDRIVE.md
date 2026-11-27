# Overdrive OS + OBDESP

Overdrive grew out of a simple goal: make an inexpensive Android head unit feel like it actually belongs in the car. What started as a full-screen dashboard now brings together live engine data, media, diagnostics, lighting, welcome chimes, and 23 very different dashboard experiences.

This page follows the build from the Android dashboard to the wired vehicle adapter. It covers the hardware, the displays, and what has been tested on a real car.

![Overdrive OS dashboard](06-overdrive-os.png)

## At a glance

| Area | Documented baseline |
| --- | --- |
| Android experience | Overdrive OS 2.96.51, Android API 27, landscape-first |
| Head-unit family | XYAuto YT9216CJ and F9212B / AC8227L-class targets |
| Native layout | 1024×600, with 800×480 also render-tested |
| Dashboard choices | 23 active dashboards, including Custom Garage |
| Vehicle interface | Wired ESP32-S3 OBDESP over USB |
| Current vehicle bus | ISO 15765-4 classic CAN, 11/29-bit, 250/500 kbit/s |
| Physically validated vehicle | 2008 Mercedes-Benz B200 Turbo (W245), 11-bit/500 kbit/s |
| Lighting | Configurable footwell scenes and RPM/shift/warning bar |
| Data handling | Local-first logs with deliberate, user-controlled export |

## What it does

- Turns the home screen into a full-screen, vehicle-focused launcher.
- Shows fresh, capability-gated OBD readings and clearly marks missing or stale values.
- Brings standard emissions diagnostics, readiness information, freeze-frame review, guarded code clearing, sensor tests, and local reports into one place.
- Connects Bluetooth media metadata and controls with themed mini-players, external navigation, OEM radio and phone shortcuts, an app grid, night mode, and quick controls.
- Drives ESP lighting scenes, a configurable RPM and shift bar, coolant and fuel warning bursts, and optional ACC welcome chimes.
- Includes a draggable Custom Garage with analog or digital instruments, configurable styling, copied GIF faces, media, shortcuts, and an optional YouTube tile.
- Includes Fun Dyno and Drag Runs among the built-in apps.

Explore the [feature tour](FEATURES.md), [system architecture](ARCHITECTURE.md), and [hardware profile](HARDWARE.md).

## Vehicle compatibility

I track compatibility from the diagnostic transport and the responses the ECU actually returns. The 2008 Mercedes-Benz B200 Turbo is the physical test vehicle. Other vehicles can be good candidates when they expose standard emissions data over one of the supported classic-CAN profiles, but each ECU still decides which readings are available.

| Status | Coverage |
| --- | --- |
| **Verified in a vehicle** | 2008 Mercedes-Benz B200 Turbo (W245): standard live engine data and limited read-only module identification over 11-bit/500 kbit classic CAN |
| **Protocol-compatible candidate** | Vehicles exposing emissions OBD-II over ISO 15765-4 classic CAN using 11/29-bit identifiers at 250/500 kbit/s |
| **Implemented, road validation pending** | SAE J1979-2 / OBDonUDS live RPM, speed, and coolant on supported classic-CAN ECUs |
| **Separate experimental path** | Bluetooth Classic ELM adapters can probe additional legacy transports. Physical validation of those vehicle and adapter combinations is still pending |
| **Outside the current wired OBDESP scope** | K-line/ISO 9141 electrical hardware, J1850 PWM/VPW, CAN FD, DoIP, arbitrary CAN writes, coding, security access, and actuator tests |

See the complete [vehicle compatibility notes](VEHICLE-COMPATIBILITY.md).

## Themes and motion

The gallery has 23 active dashboards: 22 curated experiences plus Custom Garage. This media set currently highlights the original and generic designs. Franchise-referencing themes remain listed in the catalog while their artwork goes through a separate rights review.

| | |
| --- | --- |
| ![Drift](12-drift.png) | ![Drag Race](14-drag-race.png) |
| ![Turbo Buddy](17-turbo-buddy.png) | ![Inferno](18-inferno.png) |
| ![Pulse Rave](19-pulse-rave.png) | ![Corgi Groove](21-corgi-groove.png) |

Animated previews and the complete catalog are in [Themes and animations](THEMES.md). The previews use simulated telemetry and music so you can see how the gauges and effects move.

## How I label evidence

Every major claim should tell you how I know it:

- **Vehicle verified** — observed with the physical vehicle and backed by retained evidence.
- **Head-unit verified** — observed on a physical YT9216CJ or F9212B deck.
- **ESP bench verified** — observed on the physical ESP and USB subsystem.
- **Offline/simulated** — exercised through parser tests, fixtures, synthetic data, or rendered previews.
- **Experimental** — implemented with strict limits and still awaiting a required comparison or field result.
- **Outside current scope** — beyond the present hardware or supported feature boundary.

The [validation notes](STATUS.md) record what has been tested in the car and on the bench.

## Documentation index

- [System architecture](ARCHITECTURE.md)
- [Feature tour](FEATURES.md)
- [Hardware profile](HARDWARE.md)
- [Build the OBDESP hardware](OBDESP-BUILD.md)
- [Vehicle compatibility](VEHICLE-COMPATIBILITY.md)
- [Themes and animations](THEMES.md)
- [Validation status](STATUS.md)
- [Privacy model](PRIVACY.md)
- [Frequently asked questions](FAQ.md)

## A note on safety

Overdrive is an experimental enthusiast project that complements the vehicle's factory gauges and warning lamps. Use the controls while parked. Vehicle writes, coding, security access, and actuator control remain outside the supported scope.

The project is independent and unofficial. Vehicle, technology, and entertainment names and marks belong to their respective owners.

[Back to the Overdrive OS showcase](README.md)
