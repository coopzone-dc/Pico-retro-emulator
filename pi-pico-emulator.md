# Raspberry Pi Pico Retro Computers: Quick Start

This guide covers the four systems included with this SD card. You can switch systems by copying a different firmware file to the Pico; the supplied SD card has separate folders for their files.

## Before you start

- A Raspberry Pi Pico (RP2040) or Pico 2 (RP2350).
- A microSD card with the supplied files, inserted in the Pico-based board.
- A USB data cable and a serial terminal program, such as PuTTY, Tera Term, CoolTerm, minicom, or tio.

If preparing a card from `sdcard.zip`, format it as FAT32, then copy the contents of the archive's `sd-card` folder to the card's top level. The folders `apple1`, `runcpm`, `rc2040`, and `romwbw` must remain at the top level. Back up your card before editing or replacing files.

## Install or change firmware

1. Select a file from `uf2/` for Pico or `uf2_pico2/` for Pico 2: `apple1.uf2`, `apple1_withACIA.uf2`, `runcpm.uf2`, `RC2040.uf2`, or `RomWBW.uf2`.
2. Disconnect the Pico. Hold **BOOTSEL** while reconnecting it to the computer, then release the button when its USB drive appears (`RPI-RP2` on Pico; the name can vary on Pico 2).
3. Copy the selected `.uf2` file to that drive. The board restarts automatically.
4. Open the board's USB serial port in a terminal. Select the settings in the section for your system. If the board does not appear, check that the cable supports data and that the correct UF2 build was selected.

## Apple-1

Use `apple1.uf2` for the standard build. The `apple1_withACIA.uf2` variant provides the alternate ACIA cassette interface. The supplied tape images are in `apple1/tape/`; the included `BASIC` image and `BASIC.MAP` are already configured for autoloading. Do not rename the image or map file unless you also update the matching configuration.

Open a serial terminal on the Pico USB serial port. After the terminal connects, the emulator prints a banner and returns to the Woz Monitor prompt (`\`). Lowercase keyboard input is converted to uppercase. Press **Ctrl+]** to reset the emulated Apple-1; this resets the monitor while retaining RAM contents.

At the Woz Monitor prompt:

| Enter | What it does |
| --- | --- |
| `FF00` | Examine memory at address FF00 |
| `E000.E01F` | Display a range of memory |
| `0300: A9 41 20 EF FF 00` | Write bytes starting at address 0300 |
| `E000R` | Run code at E000 (starts the included Integer BASIC) |
| `C100R` | Enter the cassette interface |

Integer BASIC starts with the `E000R` command. At its `>` prompt, enter BASIC commands. The guide's image and map are supplied on the card; no manual BASIC installation is needed for the prepared card.

## RunCPM

RunCPM starts a CP/M command prompt in the terminal. The supplied card includes the boot environment under `runcpm/A/0/` and starter utilities such as `MBASIC.COM`, `PIP.COM`, `XMODEM.COM`, and `Z80ASM.COM`. For the complete included software list, read `runcpm/A/0/1STREAD.ME` on the card.

Files in the card folders correspond to CP/M drives and user areas. For example, `runcpm/A/0/` is drive A, user 0. You can add or remove ordinary CP/M files by copying them to or from the matching folder on a computer, while the Pico is disconnected. Keep the existing directory structure. Use CP/M commands such as `DIR` to see files and `MBASIC` to start BASIC.

The included card has a ready-to-use system. Instructions elsewhere for rebuilding firmware or changing Console Command Processors are for developers and are not required for normal use.

## RC2040

Use `RC2040.uf2`. This build uses the files in the card's `rc2040` folder. The folder includes two disk image variants and configuration files; the active `rc2040.ini` determines which image and serial emulation are used. Leave these files together and unchanged for the supplied setup.

Open a terminal on the Pico USB serial port. At the Small Computer Monitor (`*`) prompt, commands are entered in hexadecimal and are not case-sensitive. The included ROM provides a monitor, BASIC, and CP/M options. Common monitor commands include `*HELP` for commands, `*BASIC` to start BASIC, `*CPM` to start CP/M, and `*M 8000` to display memory. Available commands depend on the ROM build; `*HELP` shows what this build supports.

Use `*CPM` to start the included CP/M environment. The SD-card image and configuration are already supplied. Do not change image formats or configuration unless you are intentionally preparing a different disk setup.

## RC2040 with RomWBW

Use `RomWBW.uf2`. This build reads its files from the card's `romwbw` folder. The folder includes a RomWBW ROM, disk images, and configuration. Keep these files together. The bundled note at `romwbw/readme.md` describes the advanced configuration and disk image requirements.

Open a terminal on the Pico USB serial port at **115200 baud, 8 data bits, no parity, 1 stop bit (8N1)**. At the `Boot [H=Help]:` prompt, enter `H` and press Enter to see the commands available in this build. The included configuration provides boot options for CP/M and Z-System; use the boot prompt's help to select an operating system or disk.

RomWBW also includes ROM applications. Disk support and available applications depend on the selected boot option and the supplied disk images. Files saved to a RAM disk may be lost when power is removed; save important work to a persistent SD-backed disk and keep a separate backup of the card.

## More help

- [Apple1-pico source project](https://github.com/coopzone-dc/Apple1-pico)
- [RunCPM Pico SDK source project](https://github.com/coopzone-dc/RunCPM_using_pico_sdk)
- [RC2040 source project](https://github.com/coopzone-dc/RC2040)
- [RC2040-ROMWBW source project](https://github.com/coopzone-dc/RC2040-ROMWBW)
- [RomWBW documentation](https://wwarthen.github.io/RomWBW/)
- Read `rc2040/README.md`, `romwbw/readme.md`, and `runcpm/A/0/1STREAD.ME` on the supplied card for details specific to the included files.
