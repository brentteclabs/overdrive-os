# Validation status

Reviewed November 27, 2026.

## Baseline

| Component | Documented version | Status |
| --- | --- | --- |
| Overdrive OS | 2.96.51 | OBDonUDS road test pending |
| OBDESP | 0.6.39 | OBDonUDS discovery, decoding, and fallback exercised in software tests |
| Theme gallery | 22 built-in themes + Custom Garage | Dashboard previews run with simulated inputs |
| Head-unit layouts | 1024×600 and 800×480 | Physical decks use 1024×600. Both sizes have render and touch tests. |

## What has been tested

| Area | Evidence label | What is established | What remains open |
| --- | --- | --- | --- |
| YT9216CJ launcher | Physical head unit | Theme, navigation, media, and settings flows on several releases | Recheck new features as they land |
| F9212B | Bench head unit | Selected settings and navigation flows | Full current-version pass |
| 2008 Mercedes W245 live data | In-car | Standard Mode 01 readings on 11-bit CAN at 500 kbit/s | Broader vehicle and optional sensor coverage |
| W245 module identity | In-car, read-only | Replies from several controller families | Consistency varies by module and run |
| W245 cluster snapshot | Experimental | Offline decoding of candidate odometer and service data | Compare with the physical cluster |
| Tire pressure | Research | Raw receiver study | Confirm receiver reachability, units, wheel positions, and sample age before displaying pressures |
| OBDonUDS live data | Software tests | ECU selection, legacy fallback, and RPM, speed, and coolant decoding | First in-car check of the current versions |
| OBDESP USB reconnect | ESP bench | USB reopen and recovery | Check final behavior through in-car cranking |
| Footwell and RPM lighting | ESP bench and visual checks | Selected patterns, colors, and warning effects on physical strips | Complete in-car electrical and optical checks |
| ACC chime | ESP bench and listening check | Selected preview cues heard through the accessory amp | Confirm timing through in-car cranking |
| Gallery | Simulated | Native dashboard rendering with demo ECU and audio data | See the [in-car compatibility record](VEHICLE-COMPATIBILITY.md) for vehicle evidence |
