# STM32F072 Breakout Board

This is a breakout (development) board based on STM32F072CBT6.

![3D model](/pics/3d-model.jpg)
![Assembled](/pics/assembled.jpg)

This was my first experience designing and manufacturing a PCB. My main goal was to design a blue-pill-like microcontroller board but based on the Cortex-M0 architecture.

- It features an LDO voltage regulator to convert the 5V VBUS to 3.3V used by the MCU and other modules.
- There is a power-good LED and a user LED onboard.
- A 8MHz and a 32.768kHz crystal is used to provide accurate clock timings to the MCU.
- An ESD protection IC is employed to protect the USB D+/D- lines against surge events.
- USB type-C is used instead of the usual Micro-USB because we live in 2026.
- This board is fully compatible with 2.54mm pitch breadboards and sits symmetrical on them unlike the blue-pill!

## Schematic

![PCB layout](/pics/schematic.jpg)

## PCB Layout

![PCB layout](/pics/pcb-layout.jpg)
![PCB layout top layer](/pics/pcb-layout-top.jpg)
![PCB layout top bottom layer](/pics/pcb-layout-bottom.jpg)
