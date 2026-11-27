# System architecture

The head unit runs the dashboard, media controls, and diagnostic screens. The ESP32-S3 sits between the deck and the car. It passes vehicle data over USB and handles the lights and welcome chime locally.

```mermaid
flowchart LR
    Phone["Phone"] <-->|Bluetooth media| Deck["Android head unit<br/>Overdrive OS"]
    Deck <-->|Wired USB| ESP["OBDESP<br/>ESP32-S3"]
    ESP <-->|Classic CAN| Vehicle["Vehicle OBD-II port<br/>CAN-capable ECU"]
    ESP --> Lights["Footwell + RPM lighting"]
    ESP --> Chime["Optional welcome-chime amp"]
    LAN["Local 2.4 GHz network"] <--> ESP
    Deck --> Apps["Maps, factory radio, phone link, apps"]
```

## From the ECU to the screen

Overdrive checks which standard readings the ECU offers. OBDESP passes the replies up over USB, and the dash only displays valid, recent readings. If a sensor or the connection drops out, its reading becomes unavailable. Recording is optional and stays on the deck until you export it.

## What runs on the adapter

The ESP animates the LEDs and plays the welcome chime without adding those requests to the vehicle bus. It turns the managed lighting off if USB disconnects or updates stop. The local browser interface offers sensor and workshop views such as this simulated freeze-frame result.

![OBDESP browser workshop showing a simulated freeze-frame result](workshop-freeze-frame.png)
