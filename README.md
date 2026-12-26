# ESP32 Homey Wall Panel

ESP-IDF firmware for an ESP32-S3 based wall panel intended to integrate with Homey.

## Current status

The source and physical installation are separate; see [STATUS](docs/STATUS.md)
for the last recorded installed app, OTA limitations and unresolved physical
verification. Git is the factual source for the live main ref.

## Prerequisites

- macOS or Linux
- Git
- ESP-IDF v6.0.1 installed at `~/GitHub/esp-idf-v6.0.1`
- ESP-IDF v6.0.1 environment activated

## Build

```bash
cd ~/GitHub/ESP32-Homey-Wall-Panel
source ~/GitHub/esp-idf-v6.0.1/export.sh
idf.py set-target esp32s3
idf.py build
```

## Repository workflow

Read [AGENTS.md](AGENTS.md), the active task and relevant [DEVELOPMENT.md](DEVELOPMENT.md)
sections. Consult [project instructions](PROJECT_INSTRUCTIONS.md) and relevant
validation/design evidence for firmware, device, OTA or Homey work.
Historical handoff remains available but is not mandatory startup context.
Build instructions are offline only and never authorize flash or device access.
