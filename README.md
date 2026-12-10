# 702 MAX6675 Soldering Station

A simple soldering station based on the Hakko 907 / 702 soldering iron, using an ATmega8 microcontroller and MAX6675 K-type thermocouple amplifier.

## Table of Contents

- [Features](#features)
- [Hardware](#hardware)
- [Software](#software)
- [Building & Flashing](#building--flashing)
- [Project Structure](#project-structure)
- [License](#license)

## Features

- **Hakko 907 / 702 compatible** — designed for use with standard 702-style soldering irons
- **PID-free on/off control** — simple hysteresis-based temperature regulation (10°C hysteresis)
- **K-type thermocouple** — MAX6675 amplifier provides 0.25°C resolution over 0–1024°C range
- **3-digit 7-segment display** — multiplexed LED display shows target and actual temperature
- **Intuitive controls** — two buttons for temperature adjustment
- **LED indicators** — red LED during heating, green LED when at temperature
- **Thermocouple error detection** — alerts when no thermocouple is connected
- **Serial debug output** — optional UART monitoring for development

## Hardware

### Microcontroller

| Parameter | Value |
|---|---|
| MCU | ATmega8 |
| Clock | 8 MHz internal RC oscillator |
| Framework | [MiniCore](https://github.com/MCUdude/MiniCore) |
| LFUSE | `0xE4` |
| HFUSE | `0xDA` |

### Pinout

#### I/O Pins

| Pin | Function | Direction |
|---|---|---|
| PB1 | Heater control | Output |
| PC5 | Green LED (at temp) | Output |
| PC4 | Red LED (heating) | Output |
| PC3 | Button LEFT | Input |
| PC2 | Button RIGHT | Input |

#### MAX6675 (SPI)

| Pin | MCU Pin | Function |
|---|---|---|
| — | PD2 | MISO |
| — | PD3 | CS (Chip Select) |
| — | PD4 | SCLK (Clock) |

#### 7-Segment Display (Segments)

| Segment | Pin | MCU Pin |
|---|---|---|
| A | PD6 | — |
| B | PB0 | — |
| C | PB3 | — |
| D | PC0 | A0 |
| E | PB4 | — |
| F | PD7 | — |
| G | PB2 | — |
| DP | PB5 | — |

#### 7-Segment Display (Digit Select)

| Digit | Pin | MCU Pin |
|---|---|---|
| Left | PD5 | D5 |
| Middle | PB7 | XTAL2 |
| Right | PB6 | XTAL1 |

### Schematic & PCB

Eagle CAD files are provided in the `PCB/` directory:

| File | Description |
|---|---|
| `PCB/702_MAX6675_solder_station_v1.sch` | Schematic |
| `PCB/702_MAX6675_solder_station_v1.brd` | PCB layout |

## Software

### Temperature Control

| Parameter | Value |
|---|---|
| Minimum temperature | 180°C |
| Maximum temperature | 450°C |
| Default temperature | 250°C |
| Hysteresis | 10°C |
| Temperature correction | +0.75°C (calibration offset) |
| Sensor read interval | 250 ms |

### Control Logic

| Condition | Heater | LEDs |
|---|---|---|
| No thermocouple | OFF | All OFF |
| Below target − 10°C | ON | Red ON |
| Below target (within hysteresis) | ON | Green ON |
| At or above target | OFF | Green ON |

### Display

- **Normal mode:** Shows current (actual) temperature
- **After button press:** Shows target temperature for 2 seconds, then switches back
- **Error mode:** Display disabled when thermocouple is disconnected

### Buttons

| Action | Effect |
|---|---|
| LEFT press | Decrease target temperature by 1°C (min 180°C) |
| RIGHT press | Increase target temperature by 1°C (max 450°C) |
| BOTH press | Reset to default temperature (250°C) |

### Serial Debug

When `DEBUG` is defined, the firmware outputs diagnostic data over UART at 9600 baud:

```
Current: 248.50°C, Target: 250.00°C, Heater: OFF
```

## Building & Flashing

### Prerequisites

- [Arduino CLI](https://arduino.github.io/arduino-cli/)
- [MiniCore](https://github.com/MCUdude/MiniCore) board package installed

### Makefile Commands

| Command | Description |
|---|---|
| `make compile` | Compile the sketch |
| `make upload` | Flash the compiled binary (port: `/dev/ttyUSB0`) |
| `make clean` | Remove build artifacts |

### Example

```bash
make compile
make upload PORT=/dev/ttyUSB0
```

### Build Configuration

| Parameter | Value |
|---|---|
| FQBN | `MiniCore:avr:8` |
| Board options | `clock=8MHz_internal` |
| MCU | `atmega8` |
| F_CPU | `8000000L` |
| Build directory | `./build` |

## Project Structure

```
.
├── LICENSE                          # GNU GPL v3
├── README.md                        # This file (English)
├── README_RU.md                     # Russian version
├── .gitignore
├── PCB/
│   ├── 702_MAX6675_solder_station_v1.sch   # Eagle schematic
│   └── 702_MAX6675_solder_station_v1.brd   # Eagle PCB layout
└── src/
    ├── Makefile                     # Build/flash rules
    └── 702_MAX6675_solder_station/
        └── 702_MAX6675_solder_station.ino   # Firmware source
```

## License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.
