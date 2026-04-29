# Wiring and GPIO Mapping (Raspberry Pi Pico W)

This document maps the provided firmware pins to the Wokwi hardware diagram and real Pico W headers.

## Assumptions

- The supplied firmware pin arrays are the source of truth.
- The Wokwi board part is `wokwi-pi-pico`; mapping is compatible with Pico W GPIO numbering.
- 1kΩ resistors (`rp1..rp4`) form a shared pull-up chain to 3V3 for keypad rows R1..R4.

## Components List

- 1x Pico/Pico W board
- 1x 4x4 matrix keypad
- 12x LEDs
- 12x 220Ω resistors in series with LEDs (`r1..r12`)
- 4x 1kΩ resistors (`rp1..rp4`) tied to keypad rows and 3V3

## Keypad GPIO Mapping

| Keypad Signal | Pico GPIO | Firmware Symbol |
|---|---:|---|
| R1 | GP26 | `rowPins[0]` |
| R2 | GP22 | `rowPins[1]` |
| R3 | GP21 | `rowPins[2]` |
| R4 | GP20 | `rowPins[3]` |
| C1 | GP19 | `colPins[0]` |
| C2 | GP18 | `colPins[1]` |
| C3 | GP17 | `colPins[2]` |
| C4 | GP16 | `colPins[3]` |

## LED GPIO Mapping

> LEDs are active-high in firmware (`digitalWrite(..., HIGH)` turns them on).

| LED Label | LED Color | Pico GPIO | Firmware Index |
|---|---|---:|---:|
| 1 | Blue | GP11 | `ledPins[0]` |
| 2 | Blue | GP10 | `ledPins[1]` |
| 3 | Blue | GP9 | `ledPins[2]` |
| 4 | Blue | GP8 | `ledPins[3]` |
| 5 | Blue | GP7 | `ledPins[4]` |
| 6 | Blue | GP6 | `ledPins[5]` |
| 7 | Blue | GP5 | `ledPins[6]` |
| 8 | Blue | GP4 | `ledPins[7]` |
| A | Red | GP3 | `ledPins[8]` |
| B | Red | GP2 | `ledPins[9]` |
| C | Red | GP28 | `ledPins[10]` |
| D | Red | GP27 | `ledPins[11]` |

## Power and Ground

- All LED cathodes connect to Pico GND (`pico:GND.4` in diagram).
- Keypad row pull-up network is tied to Pico 3V3.
- Logic levels must remain 3.3V-compatible.

## Functional Key-to-LED Behavior

- `1..8`: turn on matching blue LED only (latching ON, no auto-off).
- `9`: turn on all blue LEDs (1..8).
- `0`: turn off all blue LEDs (1..8).
- `A..D`: turn on matching red LED only.
- `*`: turn on all red LEDs (A..D).
- `#`: turn off all red LEDs (A..D).
