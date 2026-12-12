---
layout: project
year: June 2025 - August 2025
title: E-Scooter Battery Telemetry for a Trip-Range Estimator
order: 1
featured: true
excerpt: "Live battery and speed data for an electric scooter, the data behind a real-time trip-range estimator: an ESP32 reads the battery and the motor speed and streams both to an Android app over Bluetooth, and the app computes the remaining distance. The scooter's battery board had no datasheet, so I reverse-engineered its RS485 protocol byte by byte and filtered the motor's Hall-sensor glitches in software."
highlights:
  - "Reverse-engineered the undocumented RS485 protocol of the battery management board (BMS) by sniffing the vendor app's traffic, then decoded its 308-byte response frame."
  - "Removed ~50 ns glitch pulses from the motor Hall-sensor signal in software: 100% of glitch noise eliminated, 99.9% speed accuracy."
  - "Streamed speed, voltage and state of charge to an Android app over BLE using a 12-byte frame I defined."
project-url: https://github.com/qm286/Decode-E-scooter-Battery
project-image: assets/images/projects/telemetry/img1.png
thumbnails:
  - assets/images/projects/telemetry/img1.png
  - assets/images/projects/telemetry/img2.png
  - assets/images/projects/telemetry/img3.png
images:
  - src: assets/images/projects/telemetry/detail-1.png
  - src: assets/images/projects/telemetry/detail-2.png
  - src: assets/images/projects/telemetry/detail-3.jpg
  - src: assets/images/projects/telemetry/detail-4.png
  - src: assets/images/projects/telemetry/detail-5.jpg
  - src: assets/images/projects/telemetry/detail-6.png
  - src: assets/images/projects/telemetry/detail-7.png
  - src: assets/images/projects/telemetry/detail-8.png
tags: [Low-level C Programming, Signal Analysis, Reverse-Engineering, Android OS, Bluetooth GATT, ESP32, Saleae Logic, Prototyping]
comments: true
---
## Goal and result

**Goal.** A trip-range estimator needs live, trustworthy numbers from the scooter: how much charge is left, how fast it is going, how hard the battery is working. The scooter's battery management board (BMS) gave none of that out, and its vendor shipped no datasheet or register map.

**Result.** An ESP32 now reads the battery data over RS485 and the motor speed from a Hall sensor, and streams both to an Android app over BLE, where the remaining distance is computed. Speed accuracy is 99.9% and 100% of the sensor's glitch noise is removed. I also repaired the battery board itself.

## The three hard problems

**1. Getting data out of a board with no documentation.** The manufacturer's Modbus documentation did not work: every register read I tried was rejected. So I stopped treating the datasheet as the truth, connected an RS485-to-USB adapter, and watched what the vendor's own Windows app sent to the board. Its exchange was two initialization commands followed by a query every 400 ms, and each query returned a 308-byte frame. The ESP32 only had to replay that sequence.

**2. Decoding 308 bytes.** I mapped the frame byte by byte in a spreadsheet: capture a frame, compare the bytes that change with the numbers the vendor app displays, force a known state change, repeat. The key discovery was that multi-byte values are stored little-endian, which unlocked most fields: cell voltages, signed current (negative while discharging), state of charge, remaining and total capacity, and pack voltage. Not all 308 bytes are decoded; I decoded the ones the dashboard needs.

**3. A noisy speed signal.** Speed comes from pulse counting on the motor's Hall-effect sensor. Using a Saleae logic analyzer I found a ~50 ns glitch on every pulse. I fixed it in software, with a filter on the pulse signal, not with extra hardware, and speed accuracy is 99.9%.

## How the system fits together

- **Scooter side:** ESP32 microcontroller with an RS485-TTL module (UART with a direction-control pin) for the battery board, and a GPIO plus timer for the Hall pulses.
- **Link:** an ESP32 BLE GATT server notifies a 12-byte frame (speed, voltage, state of charge) to the phone.
- **Phone side:** an Android (Kotlin) client receives the data, shows it live, and computes the remaining distance. The ESP32 does not do that calculation.
- **Repair:** I found and replaced a shorted MOSFET and PSRAM components on the battery board and fixed a short on the battery line by debugging down to the transistor level.
- **Prototype:** wired on a pre-made blank PCB.

## Tools and stack

C/C++ on ESP32 (BLE GATT notify, UART/RS485), Kotlin (Android), Saleae Logic analyzer, Serial Port Monitor, Excel for the byte map. Source: [github.com/qm286/Decode-E-scooter-Battery](https://github.com/qm286/Decode-E-scooter-Battery).
