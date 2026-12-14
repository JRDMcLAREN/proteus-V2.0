# PROTEUS V2.0

Based on Proteus ECU from mck1111

This is 2-layer PCB version fully compatible with original.
For all major changes see [changelog.md](https://github.com/JRDMcLAREN/proteus-V2.0/blob/main/changelog.md)

A high-featured board compatible with [rusEFI](https://github.com/rusefi/rusefi) firmware.
And also work with [epicEFI](https://epicefi.com) firmware.

[Proteus Manual](https://github.com/rusefi/rusefi/wiki/Proteus-Manual)

# Hardware Features

## Microcontroller

- Fully compatible with several STM32F4 and STM32F7 parts, including the STM32F427ZGX, STM32F767ZIx, STM32F429ZIx STM32F429ZGx
    - 180 MHz ARM Cortex-M7
    - 1MB / 2MB flash
    - 256 KB SRAM
    - LQFP144 package

## Connectors
Waterproof TE Connectivity AMPSEAL connectors:

- 2x 35 pin connectors
    - Board: TE 776231-1 (black, right) and 776231-2 (white, left)
    - Plug: TE 776164-1 (black, right) and 776164-2 (white, left)
- 1x 23 pin connector
    - Board: TE 776228-1
    - Plug: TE 770680-1
- 770854-1 terminals    
    

## Connectivity

- 1 Mbit/s CAN bus
- USB 2.0 full speed (12 Mbit/s), on-board or wired to connector for sealed applications
- 10-pin, 2.54mm header for ST-Link programmer

## Outputs
- 16x 4A low-side drivers
- 12x 5V ignition (or general purpose) outputs
- Dual H-bridges for electronic throttle (also supports stepper idle valve!)
- 4x 12V 3A high-side outputs

## Inputs

- 11x Analog voltage inputs
- 4x Analog temperature (5v pullup) inputs
- 2x VR crank/cam/vehicle speed inputs
- 6x hall cam/crank or digital input

## Power Supply

- Full operation from 6-24V supply
- Limited operation from 4-6V
- Dual 5v sensor supplies, 150mA each, fully protected
- Dual protected 12V external sensor supply
