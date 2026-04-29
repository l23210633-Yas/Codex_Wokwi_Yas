# Firmware Architecture

## Overview

The firmware is implemented as a single Arduino-style C++ module (`src/main.cpp`) targeting RP2040-compatible runtime environments.

## Module Breakdown

### 1) Static configuration

- `LEDS`, `ROWS`, `COLS`: compile-time dimensions.
- `keys[ROWS][COLS]`: keypad character matrix.
- `ledPins[LEDS]`: GPIO routing for each LED.
- `rowPins[ROWS]`, `colPins[COLS]`: keypad scan lines.

### 2) Peripheral object

- `Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);`
- Encapsulates matrix scanning and key decode.

### 3) Initialization (`setup`)

- Iterates through all LED pins.
- Configures each as `OUTPUT`.
- Sets all LEDs `LOW` at startup.

### 4) Main loop (`loop`)

- Polls keypad via `keypad.getKey()`.
- If key detected (`!= NO_KEY`), executes `switch` action map.
- Uses direct pin writes and small loops for grouped ON/OFF actions.
- Ends with `delay(10)`.

## Behavior Notes

- State is latching: ON commands persist until an explicit OFF command for that group.
- No debouncing logic beyond keypad library behavior and 10 ms cycle delay.
- No network/Wi-Fi logic is present.

## Build-System Note

The source is Arduino-oriented. The included top-level `CMakeLists.txt` is intentionally minimal for repository normalization and documentation completeness; a full native Pico SDK port is not included to avoid altering logic.
