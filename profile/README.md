<p align="center">
  <img src="./banner.png" alt="OpenCANTerminal" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ISOBUS-111B24?style=flat-square" alt="ISOBUS">
  <img src="https://img.shields.io/badge/J1939-111B24?style=flat-square" alt="J1939">
  <img src="https://img.shields.io/badge/CAN-70D69B?style=flat-square" alt="CAN">
  <img src="https://img.shields.io/badge/LVGL-111B24?style=flat-square" alt="LVGL">
</p>

## About OpenCANTerminal

**OpenCANTerminal (OCT)** is an open-source modular CAN terminal project for agricultural vehicles, mobile machines and custom vehicle applications.

Our goal is to create a flexible, hardware-independent platform combining standardized vehicle protocols, customizable displays, machine operation and diagnostics.

## Our vision

One terminal. Many protocols.

A modular platform that can be configured for different applications, hardware platforms and communication interfaces.

### Planned capabilities

- ISOBUS Virtual Terminal (ISO 11783)
- ISOBUS Tractor ECU (TECU)
- SAE J1939 vehicle monitoring
- Custom CAN dashboards
- Machine-specific user interfaces
- Diagnostics and data logging
- Multiple independent CAN interfaces
- Additional communication protocols

### Target platforms

| Platform | Role |
| --- | --- |
| ESP32-S3 | Primary embedded platform |
| ESP32-P4 | Future high-performance platform |
| Linux | Development, simulation and testing |

## Development status

OpenCANTerminal is currently in early development.

The initial development focus is an ISOBUS Virtual Terminal based on LVGL, targeting ESP32-S3 hardware and supported by a Linux-based development and test environment.

Additional capabilities will be introduced progressively.

The source code is not yet publicly available.

## Building on open-source technology

- [LVGL](https://github.com/lvgl/lvgl)
- [AgIsoStack++](https://github.com/Open-Agriculture/AgIsoStack-plus-plus)
- [ESP-IDF](https://github.com/espressif/esp-idf)

---

<p align="center">
  <b>OpenCANTerminal</b><br>
  One terminal. Many protocols.
</p>
