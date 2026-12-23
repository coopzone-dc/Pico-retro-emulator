# Pi Pico Retro Computer SD Card

This project provides a prepared SD card image and firmware for four retro computer systems that run on a Raspberry Pi Pico (RP2040) or Pico 2 (RP2350): Apple-1, RunCPM, RC2040, and RC2040 with RomWBW.

## Get started

1. GitHub cannot upload the large disk image files individually, so they are provided inside `sdcard.zip`. Unzip the archive, then copy the contents of its `sd-card` folder to a FAT32 SD card's top level. Keep the system folders (`apple1`, `runcpm`, `rc2040`, and `romwbw`) together; each firmware uses its own folder.
2. Choose the matching firmware from `uf2/` (Pico) or `uf2_pico2/` (Pico 2). Builds without `_spi` use the current SD-card library and are recommended for modern cards. Builds with `_spi` use the legacy library for older SD cards under 2 GB.
3. Connect the board to your computer while holding **BOOTSEL**. Release the button when the USB drive appears, then copy the chosen `.uf2` file to it. The board restarts into that system.
4. Open a serial terminal on the board's USB serial port. Settings depend on the selected system; see its guide below. If you change systems, copy the corresponding firmware again. Leave the SD card inserted while using the system.

The supplied card includes starter files and disk images. Back up the card on your computer before changing its contents.

## Choose a system

- [Apple-1](pi-pico-emulator.md#apple-1): Woz Monitor, Integer BASIC, and other tape images.
- [RunCPM](pi-pico-emulator.md#runcpm): CP/M with files stored in folders on the SD card.
- [RC2040](pi-pico-emulator.md#rc2040): an RC2014-style Z80 system with monitor, BASIC, and CP/M disk images.
- [RC2040 with RomWBW](pi-pico-emulator.md#rc2040-with-romwbw): RomWBW with CP/M, Z-System, BASIC, and disk images.

See the [quick-start and operating guide](pi-pico-emulator.md) for system-specific instructions.

## PCB files and circuit overview

- **Schematic:** [schematic/Schematic_pico-runcpm_2026-12-15.svg](schematic/Schematic_pico-runcpm_2026-12-15.svg)
- **Gerber and drill files:** [gerbers/Gerber_pico-runcpm_PCB_pico-runcpm_2026-12-15.zip](gerbers/Gerber_pico-runcpm_PCB_pico-runcpm_2026-12-15.zip), ready to provide to a PCB manufacturer.

The schematic is for the Pico-based board used by these emulator projects. The Pico connects to the microSD card over SPI for system files and disk images. It also includes a reset switch and cassette audio connections: GP0 provides audio output, while GP26/ADC0 receives audio through a biasing and coupling network. The circuit lets compatible firmware use a physical cassette recorder as well as the SD-card tape images described in the operating guide.

## Project sources

- [Apple1-pico](https://github.com/coopzone-dc/Apple1-pico)
- [RunCPM using Pico SDK](https://github.com/coopzone-dc/RunCPM_using_pico_sdk)
- [RC2040](https://github.com/coopzone-dc/RC2040)
- [RC2040-ROMWBW](https://github.com/coopzone-dc/RC2040-ROMWBW)
