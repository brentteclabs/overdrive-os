# Vehicle compatibility

## The short answer

Compatibility follows the vehicle protocol and the data its ECU actually reports. The only car physically validated so far is a **2008 Mercedes-Benz B200 Turbo (W245)** using ISO 15765-4 classic CAN with 11-bit identifiers at 500 kbit/s.

Other classic-CAN vehicles may work with standard emissions data, but each one still needs a real vehicle test before it joins the verified list.

## Compatibility at a glance

| Status | Coverage |
| --- | --- |
| **Verified in-car** | 2008 Mercedes-Benz B200 Turbo W245 with generic live engine data and limited read-only module identification over 11-bit/500 kbit classic CAN |
| **Protocol-compatible candidate** | Vehicles that expose emissions OBD-II over ISO 15765-4 classic CAN with 11-bit or 29-bit identifiers at 250 or 500 kbit/s |
| **Offline-tested candidate** | SAE J1979-2, often called OBDonUDS, with live RPM, road speed, and coolant data over supported classic-CAN profiles |
| **Separate Bluetooth path** | Bluetooth Classic ELM-compatible adapters can probe CAN, KWP fast and slow initialization, ISO 9141-2, J1850 PWM, and J1850 VPW |
| **Requires other hardware** | CAN FD, DoIP, K-line, and J1850 through the wired OBDESP |

## What “compatible” really means

A working connection needs every link in the chain to line up:

1. The adapter must support the vehicle’s electrical interface.
2. The Android head unit must be able to communicate with that adapter.
3. A vehicle ECU must answer on a supported diagnostic profile.
4. The ECU must advertise each value the dashboard wants to use.
5. Manufacturer-specific decoding must be validated for that controller family.

That is why an OBD socket or a familiar model badge cannot answer the compatibility question by itself. Model year, market, engine, transmission, and controller revision can all change what is available.

Overdrive keeps missing, stale, malformed, and unsupported replies unavailable. It never turns them into zeroes or guessed vehicle data.

## What has been proved on the W245

Real in-car captures have demonstrated standard live engine data and read-only identity responses from several controller families. Across the captured sessions, responses were received from the engine, ABS and stability controller, body controller, instrument cluster, ignition system, climate system, door controllers, SRS controller, and CVT controller.

One bounded collection returned 12 of the 13 configured module identities. Results varied between later sessions, which is normal evidence of an intermittent or temporarily unavailable reply. Silence by itself never proves that a controller is missing.

This evidence applies to the tested vehicle. Other W245 years, engines, transmissions, trims, markets, and controller revisions still need their own validation.

## Where the Mercedes-specific features stand

The Mercedes work stays intentionally narrow and read-only.

| Feature | Current status |
| --- | --- |
| W245 controller identification | Verified on the test vehicle |
| Generic engine emissions data | Verified when advertised by the engine ECU |
| SRS and CVT identity responses | Verified as identification only |
| Enhanced SRS or CVT fault coverage | Outside the current feature set |
| Odometer and ASSYST service snapshot | Implemented as a guarded candidate and awaiting comparison with the physical cluster |
| Steering, brake, and exterior-light signal decoding | Candidate capture only and kept away from live dashboard data |
| Tire-pressure receiver and wheel records | Research stage with in-car validation still pending |
| Coding, adaptations, resets, and actuator control | Outside the project scope |

An identity response confirms that the expected controller answered. Proprietary live data and enhanced diagnostic functions require separate evidence.

## Current wired OBDESP coverage

The wired OBDESP currently handles:

- ISO 15765-4 classic CAN
- 11-bit and 29-bit diagnostic identifiers
- 250 and 500 kbit/s
- Capability-gated standard emissions data
- Limited SAE J1979-2 live data
- Selected identity-gated Mercedes W245 reads

These vehicle interfaces require different or additional protected hardware:

- ISO 9141 and K-line
- Legacy KWP electrical interfaces
- SAE J1850 PWM and VPW
- CAN FD
- DoIP and Ethernet diagnostics
- Fault-tolerant body CAN
- Single-wire CAN

An older J1850 vehicle is therefore outside the current wired OBDESP coverage. The separate Bluetooth adapter path can probe those legacy protocols, but adapter and vehicle compatibility still need physical validation.

## Standard OBD-II data

When the responding ECU advertises and returns them, Overdrive can use values such as:

- Engine speed and road speed
- Coolant, intake, ambient, oil, and catalyst temperatures
- Fuel level, fuel trims, fuel pressure, and consumption rate
- Engine load, throttle position, and accelerator position
- Intake airflow, manifold pressure, and barometric pressure
- Ignition advance and injection timing
- Engine torque values
- EGR and evaporative-system values
- Engine runtime and distance counters
- ECU supply voltage when reported by the ECU

The broader read-only diagnostic view also covers emissions readiness, check-engine-light state, generic emissions trouble codes, VIN and ECU identification records, calibration information, freeze-frame zero, and manually selected sensor groups.

Code clearing exists as a guarded, user-confirmed emissions function. This showcase does not document diagnostic write procedures.

## OBDonUDS status

The wired OBDESP can detect SAE J1979-2 over the supported classic-CAN profiles. The current implementation covers engine RPM, road speed, and coolant temperature, along with the dashboard features driven by those readings.

Firmware and application tests cover discovery, ECU selection, supported-data checks, malformed replies, and fallback to legacy OBD-II. Physical in-car validation is still pending, so this remains a candidate capability.

## Bluetooth adapter path

The Android application also supports user-selected Bluetooth Classic serial OBD adapters. Its protocol discovery can probe:

- CAN 11-bit at 500 kbit/s
- CAN 29-bit at 500 kbit/s
- CAN 11-bit at 250 kbit/s
- CAN 29-bit at 250 kbit/s
- KWP fast initialization
- KWP slow initialization
- ISO 9141-2
- J1850 PWM
- J1850 VPW

Results still depend on the adapter’s firmware, electrical interfaces, Bluetooth behavior, and the vehicle itself. BLE-only adapters use a different transport and are outside this connection path.

## What this project does not claim

This showcase makes no claim of universal OBD-II compatibility. It also leaves these areas outside the supported scope:

- Complete manufacturer-level diagnostics
- Enhanced ABS, SRS, transmission, or body-controller fault coverage
- Immobilizer and security-gateway access
- ECU coding or programming
- Adaptations, relearns, and service resets
- Injector, coil, cylinder, or other actuator tests
- Unrestricted vehicle-bus transmission
- Validated live factory tire pressures
- Generic multi-ECU inventory
- CAN FD and DoIP
