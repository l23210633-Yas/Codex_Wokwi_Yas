cmake_minimum_required(VERSION 3.13)
project(pico_keypad_led_controller C CXX ASM)

# Note: source code uses Arduino APIs (setup/loop, pinMode, digitalWrite) and Keypad library.
# This CMake file is provided for repository completeness/documentation and may require an
# Arduino-Pico compatible build system adaptation for native Pico SDK builds.

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

add_custom_target(firmware_sources ALL
  SOURCES src/main.cpp
)
