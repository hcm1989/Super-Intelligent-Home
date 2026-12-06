# Super Intelligent Home

**QE CyberHome** — A modular, MQTT-based intelligent home energy and control system.

This repository is the public umbrella project that brings together the main components of the Super Intelligent Home / QE CyberHome system. It documents the overall architecture and links to the individual repositories that implement each part of the system.

The system is designed around a central Raspberry Pi that runs Home Assistant and an MQTT broker, with specialized edge devices (ESP32-S3, ESP-01, Jetson) handling sensors, energy metering, relays, and local intelligence.

## Architecture Overview

- **Sabretooth** — ESP32-S3 board for relays, LEDs, fans, DHT sensors, and digital inputs (Sentinel)
- **Mystique** — ESP-01 + Countis E03 energy meter (power, voltage, current, frequency, energy)
- **Apocalypse** — NVIDIA Jetson for advanced processing / AI tasks (status leaf)
- **magneto-api** — FastAPI gateway that exposes telemetry and control to clients (web and desktop never talk directly to MQTT or devices)
- **magneto-web** — Next.js web dashboard
- **magneto-desktop** — Tauri desktop application (Windows)

Clients (web and desktop) communicate **only** with the FastAPI gateway. The gateway is the single point of access to MQTT, Home Assistant, and the edge devices.

## Component Repositories

| Component | Repository | Role |
|-----------|------------|------|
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

### Local Photos

![New installation](images/new.jpeg)

*Current installation of the system.*

![Previous setup](images/old.jpeg)

*Earlier version of the hardware setup.*

### Photos from development process (from [@heldercmateus](https://x.com/heldercmateus))

### Installed System with Tron Mode Lighting
![Tron Mode](https://pbs.twimg.com/media/G93aG-RXoAAYb6K.jpg)

*Installed electrical cabinet with the system running in Tron mode lighting.*

[View post](https://x.com/heldercmateus/status/2008000844416086118)

### Custom Smart Home Control Hub Prototype
![Control Hub](https://pbs.twimg.com/media/HNWXC0KW0AAT5h2.jpg)

*Custom Smart Home control hub with relays, fans, ESP32, and expansion options.*

[View post](https://x.com/heldercmateus/status/2077732885193171250)

### Mystique Energy Meter Module
![Mystique](https://pbs.twimg.com/media/HX07SMuW4AAY9S-.jpg)

*Mystique module (ESP-01 + RS485 converter) that reads the home energy meter. Real hardware vs. 3D model.*

[View post](https://x.com/heldercmateus/status/2124920073379028996)

### Energy Bill Verification
[View post about meter vs supplier bill comparison](https://x.com/heldercmateus/status/2124674591750496656)

## Related Portfolio

This project is part of the work showcased in the personal portfolio:

**[CircuitCodeCraft](https://github.com/hcm1989/CircuitCodeCraft)**

## Notes

- Most individual component repositories are currently private. This umbrella repository provides a public overview and links.
- MQTT topics use the prefix `qe/asteroid-m/` (and `qe/apocalypse/` for the Jetson).
- **Security**: Never commit passwords, API tokens, MQTT credentials, local IP addresses, or certificates. Always use environment variables, `.env` files (gitignored), or local secrets. This repository and the public documentation contain no real credentials.
- The system is under active development.

---

*Developed by Hélder Mateus — Electrical, Computer and Software Engineer*
