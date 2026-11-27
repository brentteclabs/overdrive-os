# Building the ESP32-S3 OBD adapter

OBDESP is the small box between the car's diagnostic socket and the Android head unit. The ESP32-S3 handles USB and the CAN controller. The SN65HVD230 takes care of the electrical interface to the car. This page covers the USB-powered classic-CAN hardware from the working build. The Overdrive app and adapter firmware are private, so readers need their own compatible software to exchange OBD-II data.

> [!WARNING]
> **Build and wire this adapter at your own risk.** These instructions are provided as is, without warranty. To the extent permitted by law, the author is not liable for damage to your vehicle, head unit, adapter, or other equipment, or for data loss resulting from following this guide.
>
> Disconnect power before changing the wiring. Verify the pinout and supply voltages for your exact hardware, then bench-test before plugging in to the vehicle.

## Parts

| Part | Role |
| --- | --- |
| ESP32-S3 N16R8 dev board | The build uses a Lonely Binary board with 16 MB flash, 8 MB PSRAM, a built-in TWAI CAN controller, and native USB. |
| SN65HVD230 breakout | 3.3 V transceiver for classic high-speed CAN. Check whether the breakout already has a 120 Ω resistor across the bus. |
| Male OBD-II plug or pigtail | Carries CAN high, CAN low, and signal ground from the car. Use a plug with clearly numbered pins. |
| USB data cable | Powers the ESP32-S3 from the head unit and carries data to it. Use the port marked USB for native USB on the two-port board. |
| Short twisted CAN pair, enclosure, and strain relief | Keeps the signal wires together and prevents the connector from pulling on the board. |
| Multimeter and optional known-good classic-CAN interface | Useful for checking the harness and testing on an isolated bench bus before going near the car. |

The CAN controller is already on the ESP32-S3. The breakout is the transceiver, so this layout needs no separate MCP2515 controller.

## Wiring

| From | To |
| --- | --- |
| ESP32-S3 GPIO17, CAN transmit | SN65HVD230 D or TXD input |
| ESP32-S3 GPIO16, CAN receive | SN65HVD230 R or RXD output |
| ESP32-S3 3V3 | SN65HVD230 VCC |
| ESP32-S3 ground | Transceiver ground and OBD-II pin 5, signal ground |
| SN65HVD230 CANH | OBD-II pin 6 |
| SN65HVD230 CANL | OBD-II pin 14 |
| Head-unit USB host | ESP32-S3 native USB |
| OBD-II pin 16, vehicle battery power | Leave unconnected in this USB-powered build |

On a bare SN65HVD230 design, follow the data sheet for the RS pin. A connection to ground selects high-speed mode. On a breakout, check the board markings and schematic before altering any pads. Connector drawings can show either the mating face or the wire side. Trust the numbered pins on the connector.

## First power-up and bench checks

1. With everything unplugged, use continuity checks to confirm the signal ground and CAN pair. Check that pin 16 has no connection to the board and that the 3.3 V rail has no short to ground.
2. Power the board over USB with the vehicle connector unplugged. Confirm the board enumerates over native USB and the transceiver is on the 3.3 V rail. USB enumeration confirms the host link only.
3. If you have a second CAN node, test the pair on an isolated bench bus. Use 120 Ω at each end, counting resistors fitted to the modules. With both nodes unpowered, two 120 Ω terminations in parallel read about 60 Ω across CANH and CANL.
4. Before attaching to an already terminated vehicle bus, remove or disable the adapter breakout's extra 120 Ω termination if fitted. Verify the finished wiring and put it in an insulated enclosure with strain relief. Use an automotive-rated interface if you need a permanent installation.
5. With the car parked, use a supported classic-CAN profile and confirm a real standard OBD reading against a known-good scanner. On the test Mercedes W245, the verified profile uses 11-bit identifiers at 500 kbit/s.

The board gets its power from USB. Keep vehicle battery power and any separate 5 V supply off the USB rail. This prototype uses one classic-CAN link. See the [vehicle compatibility notes](VEHICLE-COMPATIBILITY.md) for the tested car and limitations.

## Optional lighting and welcome chime

| Add-on | Hardware in the build |
| --- | --- |
| Footwells | Two 12-pixel WS2811 runs form one 24-pixel chain. The controller's data output is GPIO4. |
| RPM and shift bar | A 46-pixel WS2812B strip with a separate data output on GPIO21. |
| LED signal level | The recommended circuit uses a 74AHCT125 buffer to bring the 3.3 V data signals up to the 5 V LED level. |
| Chime | MAX98357A I²S mono amplifier and a dedicated 4 Ω, 3 W speaker. The documented I²S signals are GPIO38 for BCLK, GPIO39 for word select, and GPIO40 for data. |
| Add-on power | Use separately regulated, appropriately fused power for the LED and audio loads. Size it for the actual strips and their maximum expected current. Share signal ground with the ESP32 and keep the separate 5 V outputs off the USB power rail. |

Connect the speaker across the amplifier outputs. Both speaker wires stay isolated from ground and the car stereo speaker wiring. Bring up the optional outputs one at a time after the basic USB and CAN adapter works.

Manufacturer references: [Lonely Binary board pinout](https://learn.lonelybinary.com/pinouts/esp32-s3) · [Espressif ESP32-S3 reference](https://documentation.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) · [Texas Instruments SN65HVD230](https://www.ti.com/product/SN65HVD230) · [Analog Devices MAX98357A](https://www.analog.com/en/products/max98357a.html)

[Overdrive build overview](OVERDRIVE.md) · [Showcase home](README.md)
