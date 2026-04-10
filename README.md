# BeeEye Board

BeeEye Board is a complete KiCad project for the BeeEye Station — a system designed to collect sensor data via 1-Wire and BLE, and transmit it over LoRa.

Firmware for this board is available here:  
👉 https://github.com/Sleepyowl/BeeEyeFirmware

---

## Features

- nRF52811 SoC (BLE support)
- SX1262 LoRa module
- External RTC with supercapacitor backup
- External I²C-to-1-Wire bridge
- Battery voltage sensing (high-side gated divider)
- 3× 1-Wire connectors with TVS protection
- UART connector
- I²C connector
- SWD interface: Tag-Connect TC2030 (6-pin, no legs)

---

## Known Issues

- No reverse polarity protection
- No overvoltage or overcurrent protection
- No TVS protection on UART or I²C connectors

---

## Manufacturing Notes

Working prototypes were manufactured via PCBWay using the parameters below. For production or panelized versions, ENIG surface finish is recommended.

| Parameter           | Value            |
|---------------------|------------------|
| Layers              | 2                |
| Thickness           | 0.8 mm           |
| Min Track / Spacing | 4 / 4 mil        |
| Min Hole Size       | 0.3 mm           |
| Surface Finish      | HASL (Lead-Free) |