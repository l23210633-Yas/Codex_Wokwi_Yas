# Raspberry Pi Pico W Keypad-to-LED Controller

Firmware and hardware documentation for a Raspberry Pi Pico W project that reads a 4x4 matrix keypad and controls 12 discrete LEDs.

> Core behavior has been preserved from the provided source. This repository update focuses on structure and documentation.

## Repository Structure

```text
.
├── CMakeLists.txt
├── README.md
├── include/
├── lib/
├── src/
│   └── main.cpp
└── docs/
    ├── architecture.md
    ├── wiring.md
    └── diagram.json
```

## Features

- 4x4 keypad scan using `Keypad` library matrix mapping.
- Direct per-key LED control for keys `1..8` and `A..D`.
- Group control:
  - `9`: turn ON LEDs 1..8
  - `0`: turn OFF LEDs 1..8
  - `*`: turn ON LEDs A..D
  - `#`: turn OFF LEDs A..D
- 10 ms loop delay for stable polling.

## Hardware Components (from Wokwi diagram)

- 1x Raspberry Pi Pico / Pico W form factor board
- 1x 4x4 membrane keypad
- 12x LEDs (8 blue + 4 red)
- 12x 220Ω resistors (LED current limiting)
- 4x 1kΩ resistors (keypad row pull-up network to 3V3)
- Jumper wiring and common GND

## GPIO Mapping Summary

See full table in [`docs/wiring.md`](docs/wiring.md).

- Keypad rows: GP26, GP22, GP21, GP20
- Keypad cols: GP19, GP18, GP17, GP16
- LEDs: GP11..GP4 (8 blue), GP3, GP2, GP28, GP27 (4 red)

## Build/Run Options

### A) Wokwi (fastest validation)

1. Create/open a Pico project in Wokwi.
2. Use `docs/diagram.json` as the project diagram.
3. Use `src/main.cpp` as sketch source (Arduino-style RP2040 runtime).
4. Ensure the Keypad library is available in the Wokwi project.
5. Start simulation and press keypad buttons.

### B) Real Hardware (Pico W)

The provided code is Arduino-style C++ (`setup()` / `loop()`, `digitalWrite`, `Keypad.h`).

#### Using Arduino IDE / arduino-cli (recommended for this source)

1. Install **Arduino Mbed OS RP2040 Boards** or **Earle Philhower RP2040** core.
2. Install library: **Keypad** by Mark Stanley / Alexander Brevig.
3. Select board: **Raspberry Pi Pico W**.
4. Copy `src/main.cpp` content into an Arduino sketch.
5. Wire hardware according to `docs/wiring.md`.
6. Build and upload.

#### Using native Pico SDK

A minimal `CMakeLists.txt` is included for repository normalization, but the source relies on Arduino APIs and `Keypad.h`. To use Pico SDK directly, an adaptation layer is required (out of scope; behavior intentionally unchanged).

## Wi-Fi Notes

- This project does **not** use Wi-Fi functionality.
- No credentials are required or stored.

## Safety / Electrical Notes

- Keep LED current-limiting resistors in series (220Ω as in diagram).
- Ensure common GND between Pico W and peripherals.
- Avoid driving pins beyond 3.3V logic.

## Documentation

- Architecture: [`docs/architecture.md`](docs/architecture.md)
- Wiring details: [`docs/wiring.md`](docs/wiring.md)
- Source diagram: [`docs/diagram.json`](docs/diagram.json)
