---
layout: project
year: June 2025 - August 2025
title: E-Scooter Battery Telemetry for a Trip-Range Estimator
short_title: E-Scooter Battery Telemetry
order: 1
featured: true
excerpt: "Live battery and speed data from an electric scooter, streamed by an ESP32 to an Android app that computes the remaining distance. The battery board had no datasheet, so I reverse-engineered its RS485 protocol."
lead: "Live battery and speed data from an electric scooter, streamed by an ESP32 to an Android app that computes the remaining distance. The battery board had no datasheet, so I reverse-engineered its protocol."
stats:
  - value: "308 bytes"
    label: "undocumented RS485 frame, decoded"
  - value: "100%"
    label: "of ~50 ns Hall-sensor glitches removed, in software"
  - value: "99.9%"
    label: "speed accuracy"
  - value: "12 bytes"
    label: "BLE frame I defined: speed, voltage, state of charge"
flow: "Battery board → RS485 → ESP32 → BLE → Android app · also repaired the board (shorted MOSFET, PSRAM)"
hero_image: assets/images/projects/telemetry/detail-7.png
hero_alt: "ESP32 board wired inside the scooter, phone showing live data"
hero_inset: assets/images/projects/telemetry/detail-1.png
hero_inset_alt: "Android app showing speed, remaining distance and state of charge"
hero_caption: "ESP32 in the scooter · app screenshot"
summary:
  what: "The scooter's battery board came with no datasheet or register map. A trip-range estimator still needs live, trustworthy numbers."
  did: "Reverse-engineered its RS485 protocol from the vendor app's traffic, decoded its 308-byte frame, filtered the motor's Hall-sensor glitches, defined a 12-byte BLE frame, and repaired the board."
  result: "<b>100%</b> of ~50 ns glitches removed in software, <b>99.9%</b> speed accuracy, live data on an Android app."
diagram: diagram-escooter.html
diagram_caption: "How the data moves: two sensors in, one microcontroller, one phone out."
project-url: https://github.com/qm286/Decode-E-scooter-Battery
project-image: assets/images/projects/telemetry/img1.png
images:
  - src: assets/images/projects/telemetry/detail-6.png
    caption: "App next to the scooter dashboard"
  - src: assets/images/projects/telemetry/detail-2.png
    caption: "Logic-analyzer capture of the Hall signal"
  - src: assets/images/projects/telemetry/detail-5.jpg
    caption: "Vendor monitor software"
  - src: assets/images/projects/telemetry/detail-1.png
    caption: "App readout"
deck:
  problems:
    - title: "No documentation"
      text: "The vendor's Modbus datasheet did not work. I watched the vendor app's RS485 traffic instead."
    - title: "Decoding 308 bytes"
      text: "Mapped the frame byte by byte against the vendor app's numbers. Values are little-endian."
    - title: "A noisy speed signal"
      text: "~50 ns glitches on every Hall pulse. Removed with a software filter: 99.9% speed accuracy."
  limits:
    - "Not all 308 bytes are decoded, only the fields the dashboard needs."
    - "Prototype on a pre-made blank board; I did not design a PCB for it."
    - "Remaining distance is computed in the Android app, not on the ESP32."
tags: [Low-level C Programming, Signal Analysis, Reverse-Engineering, Android OS, Bluetooth GATT, ESP32, Saleae Logic, Prototyping]
comments: false
---

### The three hard problems

<details open markdown="1">
<summary>1. Getting data out of a board with no documentation.</summary>

The manufacturer's Modbus documentation did not work: every register read I tried was rejected. So I stopped treating the datasheet as the truth, connected an RS485-to-USB adapter, and watched what the vendor's own Windows app sent to the board. Its exchange was two initialization commands followed by a query every 400 ms, and each query returned a 308-byte frame. The ESP32 only had to replay that sequence.

</details>

<details markdown="1">
<summary>2. Decoding 308 bytes.</summary>

I mapped the frame byte by byte in a spreadsheet: capture a frame, compare the bytes that change with the numbers the vendor app displays, force a known state change, repeat. The key discovery was that multi-byte values are stored little-endian, which unlocked most fields: cell voltages, signed current (negative while discharging), state of charge, remaining and total capacity, and pack voltage. Not all 308 bytes are decoded; I decoded the ones the dashboard needs.

</details>

<details markdown="1">
<summary>3. A noisy speed signal.</summary>

Speed comes from pulse counting on the motor's Hall-effect sensor. Using a Saleae logic analyzer I found a ~50 ns glitch on every pulse. I fixed it in software, with a filter on the pulse signal, not with extra hardware, and speed accuracy is 99.9%.

</details>

### How the system fits together

- **Scooter side:** ESP32 microcontroller with an RS485-TTL module (UART with a direction-control pin) for the battery board, and a GPIO plus timer for the Hall pulses.
- **Link:** an ESP32 BLE GATT server notifies a 12-byte frame (speed, voltage, state of charge) to the phone.
- **Phone side:** an Android (Kotlin) client receives the data, shows it live, and computes the remaining distance. The ESP32 does not do that calculation.
- **Repair:** I found and replaced a shorted MOSFET and PSRAM components on the battery board and fixed a short on the battery line by debugging down to the transistor level.
- **Prototype:** wired on a pre-made blank PCB.

### Limits, stated plainly

- Not all 308 bytes are decoded; I decoded the fields the dashboard needs.
- The prototype is wired on a pre-made blank board. I did not design a PCB for this project, and the glitch fix is software only.
- The remaining distance is computed in the Android app, not on the ESP32.

### Tools and stack

C/C++ on ESP32 (BLE GATT notify, UART/RS485), Kotlin (Android), Saleae Logic analyzer, Serial Port Monitor, Excel for the byte map. Source: [github.com/qm286/Decode-E-scooter-Battery](https://github.com/qm286/Decode-E-scooter-Battery).
