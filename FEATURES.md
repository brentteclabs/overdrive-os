# Feature tour

Overdrive started as a better home screen and gradually became the place where the useful parts of the car, phone, head unit, and OBDESP meet. The goal is simple: make important information easy to read, keep the fun parts polished, and be honest whenever a vehicle value is missing.

## Dashboard and launcher

- Opens as a full-screen landscape home experience for 1024×600 Android 8-class head units.
- Includes 22 curated dashboards and a configurable Custom Garage.
- Keeps settings, apps, navigation, media, radio, phone, diagnostics, and quick controls within the selected visual style.
- Includes Fun Dyno and Drag Runs among the built-in apps.
- Supports metric and US display units, saved per-theme options, a night dimmer, and optional night-theme switching.
- Requires a deliberate tap and ignores scrolls, drags, long presses, cancelled touches, and multitouch gestures when launching controls.
- Uses a native 1024×600 layout with 800×480 render and touch coverage.

## Live vehicle data

- Shows capability-gated engine RPM, road speed, and coolant temperature.
- Adds fuel level, throttle, engine load, intake temperature, manifold pressure, barometric pressure, and adapter voltage when the connected ECU or adapter exposes them.
- Builds the turbo and vacuum display from fresh measured manifold and barometric pressure inputs.
- Marks stale or unavailable readings clearly and keeps simulated values in the test environment.
- Detects SAE J1979-2 / OBDonUDS for RPM, speed, and coolant on supported classic-CAN ECUs. Road validation of that newer path is still pending.

## Diagnostics and records

- Reads stored, pending, and permanent emissions codes.
- Enables a Mode 04 clear after a completed stored-code read, explicit user confirmation, and ECU acknowledgement.
- Shows readiness and MIL state, VIN, calibration ID, CVN, ECU name, and freeze-frame 0 where supported.
- Provides seven manually started sensor-test groups with 52 decoded scalar parameters. Unrecognized extras stay raw so the report never has to guess.
- Records RPM with timestamp, elapsed time, value, and sample age.
- Saves bounded JSONL diagnostic sessions and simple CSV output.
- Exports only when the user chooses a USB destination, folder, or Android share target.

![Sensor-test sections](sensor-tests.png)

![Generic vehicle diagnostics while offline](vehicle-diagnostics.png)

## Mercedes W245 workshop tools

The W245 workshop area grew directly from the car used to test this project. It keeps the vehicle-specific work separate from the generic emissions tools.

- Captures read-only module identification demonstrated on the validated W245.
- Uses strictly bounded, allowlisted requests for selected vehicle-information research.
- Keeps proprietary code clearing, coding, security access, actuator control, resets, relearns, and unrestricted diagnostic passthrough outside the workshop tools.
- Treats the candidate odometer and ASSYST decoding as experimental until it is compared with the physical cluster.
- Keeps TPMS pressure publication retired while a validated wheel-pressure decoder remains unavailable.

## Media, navigation, and apps

- Uses Bluetooth AVRCP metadata and transport with artwork when the phone supplies it.
- Gives every dashboard a theme-native mini-player with elapsed and total time.
- Makes local playback seekable. Bluetooth uses a passive playhead when the deck cannot guarantee absolute remote seeking.
- Adds FFT and audio visualization when Android exposes a usable playback session and permission is granted.
- Uses bounded ACC playback recovery that respects calls, foreground apps, existing playback, and manual pause.
- Opens Google Maps externally and keeps OEM radio, Bluetooth phone and audio, phone-link, and installed-app shortcuts close at hand.
- Keeps private map credentials in the private deployment configuration.

## Custom Garage

- Uses press-and-hold drag placement with saved tile positions.
- Offers classic-round and square gauges plus large numeric, bar, graph, compact, and shortcut tiles.
- Lets the owner tune the bezel, face, needle, colors, and optional adjacent digital readout.
- Can copy a selected local GIF into app storage for a gauge face.
- Includes an optional movable YouTube tile and media controls.
- Leaves vehicle protocol support unchanged while the layout is edited.

## Lighting

- Configures the footwell and RPM-bar pixel counts independently from 1–60.
- Saves theme-following ambient scenes, palettes, speed, intensity, brightness, and layout.
- Offers 64 B-LED effects and four music-reactive choices on compatible firmware.
- Crossfades smoothly between themes. Selected music themes can add bounded playback-energy response.
- Dims the RPM bar with the headlights while preserving the saved daytime level.
- Provides a configurable full-scale point and shift cue with bounded coolant and fuel warning bursts.
- Renders animations locally on the adapter while keeping the vehicle-query rate unchanged.

The lighting settings use the current dashboard's colors and typography. Footwell and RPM brightness stay independent, and the saved daytime RPM level remains intact when headlight-aware dimming is active.

## Audio

- Plays one of eight selectable ACC welcome chimes through an optional ESP-connected I²S amplifier and speaker.
- Saves the chosen volume and provides clear preview and stop controls with bounded wake and replay behavior.
- Mixes five synthesized engine-sound profiles through the normal Android media path.
- Reuses the existing RPM stream and adds optional throttle shaping when that value is advertised and fresh.
- Treats the audio features as entertainment while the vehicle remains the authority for engine state.

## Your data stays local

- Recording starts only when the user asks for it.
- Logs and reports stay on the device until the user selects a destination.
- Raw local logs can contain a VIN or adapter identity, so they need a human review before sharing.
- Support-copy redaction removes known identity fields. Free-form user text still gets a final human check.
- The Overdrive dashboard gallery uses simulated vehicle readings and music data.
