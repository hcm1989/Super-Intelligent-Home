# Super Intelligent Home

**QE CyberHome** — A modular, MQTT-based intelligent home energy and control system.

This repository is the public umbrella project that brings together the main components of the Super Intelligent Home / QE CyberHome system. It documents the overall architecture and links to the individual repositories that implement each part of the system.

The system is designed around a central Raspberry Pi (Magneto) that runs Home Assistant and an MQTT broker, with specialized edge devices (ESP32-S3, ESP-01, Jetson) handling sensors, energy metering, relays, and local intelligence.

## Architecture Overview

- **Magneto** — Raspberry Pi central unit (Home Assistant + MQTT broker + FastAPI gateway)
- **Sabretooth** — ESP32-S3 board for relays, LEDs, fans, DHT sensors, and digital inputs (Sentinel)
- **Mystique** — ESP-01 + Countis E03 energy meter (power, voltage, current, frequency, energy)
- **Apocalypse** — NVIDIA Jetson for advanced processing / AI tasks (status leaf)
- **magneto-api** — FastAPI gateway that exposes telemetry and control to clients (web and desktop never talk directly to MQTT or devices)
- **magneto-web** — Next.js web dashboard
- **magneto-desktop** — Tauri desktop application (Windows)
- **asteroid-m** — Meta repository with MQTT contracts and system notes

Clients (web and desktop) communicate **only** with the FastAPI gateway. The gateway is the single point of access to MQTT, Home Assistant, and the edge devices.

## Component Repositories

| Component | Repository | Role |
|-----------|------------|------|
| Meta / Contracts | [asteroid-m](https://github.com/hcm1989/asteroid-m) | MQTT contracts and system notes |
| Central Unit | [magneto](https://github.com/hcm1989/magneto) | Raspberry Pi + Home Assistant MQTT package |
| API Gateway | [magneto-api](https://github.com/hcm1989/magneto-api) | FastAPI gateway on the Raspberry Pi |
| Web Dashboard | [magneto-web](https://github.com/hcm1989/magneto-web) | Next.js web client |
| Desktop App | [magneto-desktop](https://github.com/hcm1989/magneto-desktop) | Tauri desktop client (Windows) |
| ESP32-S3 Firmware | [sabretooth](https://github.com/hcm1989/sabretooth) | Relays, LEDs, fans, DHT, Sentinel inputs |
| Energy Meter | [mystique](https://github.com/hcm1989/mystique) | ESP-01 + Countis E03 energy monitoring |
| Jetson Node | [apocalypse](https://github.com/hcm1989/apocalypse) | NVIDIA Jetson status leaf |

## Key Technologies

- **Communication**: MQTT (Mosquitto), FastAPI, REST
- **Central Unit**: Raspberry Pi, Home Assistant, Python
- **Edge Devices**: ESP32-S3 (Sabretooth), ESP-01 (Mystique), NVIDIA Jetson (Apocalypse)
- **Clients**: Next.js (web), Tauri (desktop)
- **Energy Monitoring**: Countis E03 meter via Modbus / MQTT
- **Sensors & Control**: DHT, relays, LEDs, digital inputs (PCF8575)

## Project Photos

> Photos of the hardware, electrical board, and dashboards will be added here.

<!-- 
Example:
![Electrical Board](images/board.jpg)
*Main electrical board with Sabretooth and Mystique modules.*

![Dashboard](images/dashboard.png)
*Web dashboard showing real-time power and device status.*
-->

## Related Portfolio

This project is part of the work showcased in the personal portfolio:

**[CircuitCodeCraft](https://github.com/hcm1989/CircuitCodeCraft)**

## Notes

- Most individual component repositories are currently private. This umbrella repository provides a public overview and links.
- MQTT topics use the prefix `qe/asteroid-m/` (and `qe/apocalypse/` for the Jetson).
- Configuration (credentials, tokens, certificates) must never be committed. Use environment variables or local secrets files.
- The system is under active development. Architecture contracts are frozen in the `asteroid-m` repository.

---

*Developed by Hélder Mateus — Electrical, Computer and Software Engineer*
