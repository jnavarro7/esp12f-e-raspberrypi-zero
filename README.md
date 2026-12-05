# esp12f-e-raspberrypi-zero

ESP-12F (Wi-Fi) Raspberry Pi Zero hat with full GPIO connectivity, featuring the ESP8286 chip that adds wireless capability to the Pi Zero W/Nano.

## What it is

A board that adds WiFi to the original Raspberry Pi Zero without compromising GPIO pins or power delivery. The ESP-12F attaches over the SDIO interface while preserving all 40-pin header connectivity.

### Key Features

- **ESP8286 Wi-Fi chip**: Full IEEE 802.11 b/g/n support
- **GPIO passthrough**: All Pi pins accessible through the hat
- **Power distribution**: Proper level shifting for ESP32-compatible operation
- **Compact design**: Fits standard Pi Zero form factor

### Pinout

| Pin | Function | Description |
|-----|----------|-------------|
| 1 | GPIO0 | BOOTSTRAP (pull down) |
| 2 | GPIO17 | GPIO17 (PWM output) |
| 3 | SPI MOSI | Serial Peripheral Interface data out |
| 7 | SPI CS0 | Chip Select 0 (GPIO25) |
| 10 | UART TXD | Serial TX to Pi GPIO18 |

## EDA Tools

- **DipTrace** — Designed and exported in DipTrace open-source EDA suite

## Test Board

Order a test board from [OSHPark](https://oshpark.com/shared_projects/UtdJEwBY) or other fab houses.

## License

Released under the Creative Commons Attribution 4.0 License: https://creativecommons.org/licenses/by/4.0/
