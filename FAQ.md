# Frequently asked questions

## Is the source code available?

This showcase holds the build notes and gallery. The Android and OBDESP source, design files, and release packages stay in the development workspace.

## Can I run Overdrive as a standalone app?

Yes. The private Overdrive Dash tester is one APK for compatible full Android head units. It runs alongside the factory launcher and needs no root or head-unit firmware flash. Themes are available offline. Live gauges and diagnostics need a compatible OBDESP adapter over USB and data from a supported vehicle. The adapter runs its own compatible firmware.

The APK declares Android 7.0 (API 24) as the minimum. A deck still needs to allow APK installation, and the wired adapter needs a data port that supports Android USB host mode. Test screen layout, adapter detection, and reconnect after ignition sleep on each new head-unit family. Factory radio controls, Bluetooth media information, and ignition behavior can differ by model. Android Auto and CarPlay projection-only units cannot run the APK directly.

[Tested head units](HARDWARE.md) · [Android USB host requirements](https://developer.android.com/develop/connectivity/usb/host) · [Vehicle compatibility](VEHICLE-COMPATIBILITY.md)

## Can I download or install Overdrive from this repository?

This repository does not distribute APKs, firmware images, Android partition images, update archives, flashing tools, or installation instructions. Treat downloads from other locations as unofficial and untrusted.

## Will it work with my vehicle?

It may work if your vehicle exposes emissions OBD-II over ISO 15765-4 classic CAN with 11-bit or 29-bit identifiers at 250 or 500 kbit/s. The ECU also needs to advertise the values you want to use.

The physically validated vehicle is a **2008 Mercedes-Benz B200 Turbo W245**. See [Vehicle compatibility](VEHICLE-COMPATIBILITY.md) for the exact coverage and confidence levels.

## Why isn’t there a giant make and model list?

The model badge tells only part of the story. Market, model year, engine, transmission, ECU revision, adapter hardware, and diagnostic protocol can all change the result. A protocol-based compatibility page gives a much more honest answer.

## What can the wired OBDESP connect to?

The current wired OBDESP works with ISO 15765-4 classic CAN using 11-bit or 29-bit identifiers at 250 or 500 kbit/s. It reads capability-gated standard emissions data and a small set of carefully bounded Mercedes W245 information.

K-line, J1850, CAN FD, and DoIP need different or additional protected vehicle-interface hardware.

## What about older J1850 vehicles?

They fall outside the current wired OBDESP hardware. The Android application also has a Bluetooth Classic ELM-compatible path that can probe J1850 PWM and VPW. That route still depends on the adapter and needs physical validation on each vehicle.

## Does it support BLE-only OBD adapters?

The secondary wireless path uses Bluetooth Classic serial. BLE-only adapters use a different transport and are outside the current connection path.

## Can it read every ABS, airbag, transmission, or body module?

Generic coverage focuses on emissions data. The validated Mercedes W245 work adds limited read-only module identification. Enhanced codes, proprietary live values, coding, and control functions require separate implementation and validation.

## Can it clear codes?

Generic emissions code clearing exists behind explicit safeguards. It is limited to the responding emissions ECU, and this showcase does not document diagnostic write procedures. Clearing codes can erase freeze-frame and readiness evidence, and it never replaces a repair.

## Can it code modules, program keys, or run actuators?

Those operations are outside the supported scope. The project does not provide coding, immobilizer access, unrestricted bus writes, adaptations, programming, or actuator tests.

## Does it show live tire pressure?

Live factory tire pressure is still a research area. The Mercedes work currently preserves raw evidence for validation, while dashboard pressure decoding, relearn, and coding remain outside the released feature set.

## Are the screenshots live vehicle captures?

The dashboard gallery uses the app's actual renderer with demo vehicle readings and music data. The demo labels are part of the images and loops.

## Are the franchise-inspired themes included here?

You can see their names in the theme list. The gallery shows selected original and generic designs.

## Does it replace the factory gauges or warning lamps?

Overdrive is an experimental enthusiast interface designed to supplement the factory instruments. Factory warnings, safe driving, and the vehicle manufacturer’s service guidance always take priority.
