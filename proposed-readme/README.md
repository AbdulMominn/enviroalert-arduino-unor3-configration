# EnviroAlert Arduino Firmware

Arduino UNO R4 WiFi firmware for reading an MQ-2 gas sensor and sending environmental readings to EnviroAlert.

## Overview

The firmware samples the analog sensor, estimates CO, smoke and LPG levels, and updates local indicators. It can send batches of readings over Wi-Fi.

## Hardware

The source uses an Arduino UNO R4 WiFi, an MQ-2 sensor, LEDs, a buzzer and an I2C SSD1306 display. Check pin assignments in `src/main.cpp` before wiring the components.

## Technology stack

- Arduino framework and C++
- PlatformIO with the `uno_r4_wifi` environment
- WiFiS3 and ArduinoHttpClient
- ArduinoJson, NTPClient and U8g2

## How it works

The main loop schedules sensor readings and batch transmission. The firmware calculates gas estimates from sensor resistance relative to a baseline and compares them with configured thresholds. LEDs, the buzzer and the display indicate status.

These estimates depend on calibration and environmental conditions. The firmware is not a certified gas detector and should not be relied on for safety-critical monitoring.

## Setup

### Prerequisites

- PlatformIO Core or the PlatformIO IDE
- The hardware listed above and a USB connection
- Wi-Fi and access to the receiving service for data transmission

Review the pin assignments, sensor baseline and network settings in `src/main.cpp`. Keep Wi-Fi credentials out of version control.

The PlatformIO configuration declares ArduinoJson and U8g2. The source also uses ArduinoHttpClient and NTPClient. Ensure those libraries are available if the build cannot resolve their headers.

## Build and upload

From the repository root

```bash
pio run -e uno_r4_wifi
pio run -e uno_r4_wifi -t upload
pio device monitor -b 115200
```

The upload command writes the firmware to the connected board. The serial monitor speed follows `platformio.ini`.

## Project structure

```text
src/main.cpp     Firmware and sensor logic
platformio.ini   Board and build configuration
include/         Header files
lib/             Local libraries
test/            Test directory
```
