# Pi Pico Emulator SD Card

This SD card provides files for four retro computer firmware options for the Raspberry Pi Pico and Pico 2: Apple-1, RunCPM, RC2040, and RC2040-ROMWBW. The `sdcard.zip` archive contains the prepared SD card layout, including each system's files and firmware UF2s. The standalone `uf2/` and `uf2_pico2/` folders contain firmware builds for the original Pico (RP2040) and Pico 2 (RP2350), respectively.

## Firmware options

- **Apple-1** — 6502 Apple-1 emulator with Woz Monitor, tape images, and BASIC files under `apple1/`.
- **RunCPM** — Z80 CP/M emulator; its drive and user-area folders are under `runcpm/`.
- **RC2040** — RC2014-style Z80 system with its files under `rc2040/`.
- **RC2040-ROMWBW** — RC2040 running RomWBW, with ROMs and disk images under `romwbw/`.

## Select and flash firmware

1. Choose a UF2 from `uf2/` for a Raspberry Pi Pico or `uf2_pico2/` for a Pico 2. The supported firmware files are `apple1.uf2`, `runcpm.uf2`, `RC2040.uf2`, and `RomWBW.uf2` (for RC2040-ROMWBW). Apple-1 also has an `apple1_withACIA.uf2` build.
2. Hold **BOOTSEL** while connecting the board to your computer by USB, then release the button. The board appears as a drive named `RPI-RP2` or `RP2350`.
3. Copy the chosen UF2 file to that drive. The board reboots into the selected firmware. Keep the prepared SD card inserted for the system files and data.

## Quick-start guides

The combined [pi-pico-emulator.md](pi-pico-emulator.md) guide includes operating instructions for all four options. See its sections titled **Apple-1 on Pi Pico**, **RunCPM on Pi Pico**, **RC2040 on Pi Pico**, and **RC2040-ROMWBW on Pi Pico**. The same guide is included in PDF form as [pi-pico-emulator.pdf](pi-pico-emulator.pdf).
