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

Use `apple1.uf2` for the standard build. `apple1_withACIA.uf2` adds an emulated 68B50 ACIA and a second USB serial port; this is separate from the Apple Cassette Interface (ACI) described below. The supplied tape images are in `apple1/tape/`; the included `BASIC` image and `BASIC.MAP` are already configured for autoloading. Do not rename the image or map file unless you also update the matching configuration.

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

### Using the cassette interface

The Apple Cassette Interface (ACI) can read and write either a physical cassette recorder or tape image files on the SD card. From the Woz Monitor, enter `C100R` to open the ACI. At its `*` prompt, press `?` for the command summary; press Return on a blank line to leave the ACI and return to the Woz Monitor.

#### Physical cassette

The Pico board needs the ACI audio connections described in the [Apple1-pico cassette guide](https://github.com/coopzone-dc/Apple1-pico/blob/main/CASSETTE.md): GP0 (Pico pin 1) is audio output, GP26/ADC0 (pin 31) is audio input, and the Pico and recorder share ground. Use the guide's coupling, bias, and attenuation circuit between the recorder and GPIO pins. Do not connect a cassette headphone or microphone jack directly to a Pico GPIO pin.

To record memory, connect the recorder's input to the ACI output, start **Record + Play**, then type the memory range and `W`, for example `0300.03FFW`, and press Return. When the transfer finishes and the ACI returns to the Woz Monitor, stop the recorder. To load, rewind the tape, type the matching range and `R` (for example `0300.03FFR`) but do not press Return yet. Start playback, wait about 1–2 seconds into the leader tone, then press Return. The on-board LED flashes during transfer. Keep playback volume steady; if the load times out, check the connections and raise the volume slightly.

Use the same start and end addresses that were used when recording. Physical cassette commands omit a filename and return to the Woz Monitor when the transfer finishes.

#### Tape images on the SD card

SD-card tape files live in `/apple1/tape/`. Use the tape's name after the range; for example, `0300.03FFW GAME` saves memory and creates `GAME.MAP`, while `0300.03FFR GAME` loads it back to the same range. The supplied card's BASIC image is named `BASIC`, so `R BASIC` loads it using `BASIC.MAP`. If you have named the image `GAME.DAT`, include `.DAT` in the command as well. Use `L` or `DIR` at the `*` prompt to list indexed tape images. `R GAME` loads the ranges recorded in `GAME.MAP`.

To load an image automatically on cold boot, its `.MAP` file must contain the `AUTO` flag and the load range. The supplied `BASIC.MAP` is already set up this way. An optional `ENTRY` address is only a reminder shown in the listing; it does not run the program. SD-card commands stay at the ACI `*` prompt after completion.

For the full command list, wiring diagram, and troubleshooting details, see the [CASSETTE.md guide](https://github.com/coopzone-dc/Apple1-pico/blob/main/CASSETTE.md).

## RunCPM

RunCPM starts a CP/M command prompt in the terminal. The supplied card includes the boot environment under `runcpm/A/0/` and starter utilities such as `MBASIC.COM`, `PIP.COM`, `XMODEM.COM`, and `Z80ASM.COM`. For the complete included software list, read `runcpm/A/0/1STREAD.ME` on the card.

Files in the card folders correspond to CP/M drives and user areas. For example, `runcpm/A/0/` is drive A, user 0. You can add or remove ordinary CP/M files by copying them to or from the matching folder on a computer, while the Pico is disconnected. Keep the existing directory structure. Use CP/M commands such as `DIR` to see files and `MBASIC` to start BASIC.

The included card has a ready-to-use system. It runs CP/M 3 by default. For build options, including CP/M 2.2 and legacy SD-card support for cards under 2 GB, see the [RunCPM Pico SDK project](https://github.com/coopzone-dc/RunCPM_using_pico_sdk). These steps are for developers and are not required for normal use.

## RC2040

Use `RC2040.uf2`. This build uses the files in the card's `rc2040` folder. The folder includes two disk image variants and configuration files; the active `rc2040.ini` determines which image and serial emulation are used. Leave these files together and unchanged for the supplied setup.

Open a terminal on the Pico USB serial port. At the Small Computer Monitor (`*`) prompt, commands are entered in hexadecimal and are not case-sensitive. The included ROM provides a monitor, BASIC, and CP/M options. Common monitor commands include `*HELP` for commands, `*BASIC` to start BASIC, `*CPM` to start CP/M, and `*M 8000` to display memory. Available commands depend on the ROM build; `*HELP` shows what this build supports.

Use `*CPM` to start the included CP/M environment. The supplied `rc2040.ini` selects the SIO ROM, USB console, and `CPM Inc Transient Apps SIO2.img` disk image at 250 MHz. The SD-card image and configuration are ready to use; see `rc2040/README.md` for port and hardware details.

## RomWBW

Use `RomWBW.uf2`. This build reads its files from the card's `romwbw` folder. The folder includes a RomWBW ROM, disk images, and configuration. Keep these files together. The bundled note at `romwbw/readme.md` describes the advanced configuration and disk image requirements.

Open a terminal on the Pico USB serial port at **115200 baud, 8 data bits, no parity, 1 stop bit (8N1)**. At the `Boot [H=Help]:` prompt, enter `H` and press Enter to see the commands available in this build. The supplied configuration selects the Pico ROM and a combined 1K disk image at 250 MHz and 1.20 V. Only one 1K image can be loaded at a time. RomWBW supports CP/M 3 and ZPM3 with the Pico's RAM disks disabled; use the boot prompt help to select an operating system or disk.

RomWBW also includes ROM applications. Disk support and available applications depend on the selected boot option and the supplied disk images. Files saved to a RAM disk may be lost when power is removed; save important work to a persistent SD-backed disk and keep a separate backup of the card.

## Using CP/M

CP/M is a command-line operating system. At its prompt (often `A>`), type a command and press Enter. Commands are generally entered without a file extension when starting a program; CP/M finds the matching `.COM` file.

| Command | Example | What it does |
| --- | --- | --- |
| `DIR` | `DIR` | Lists files on the current drive and user area. |
| `TYPE` | `TYPE README.TXT` | Displays a text file. |
| Change drive | `B:` | Switches to drive B, if available. |
| Start a program | `MBASIC` | Starts `MBASIC.COM`, if it is on the current drive/user area or command search path. |
| `ERA` | `ERA OLD.TXT` | Deletes the named file. Check the name carefully before pressing Enter. |

The available commands depend on the CP/M version and the files on the current drive. If a command is not recognized, use `DIR` to check that its program is present. To return from an application to CP/M, use that application's exit command; for example, Microsoft BASIC commonly uses `SYSTEM`.

## A first Microsoft BASIC program

The card includes Microsoft BASIC for RunCPM (start it with `MBASIC` at the CP/M prompt). Other systems may provide a different BASIC dialect, so prompts and file commands can vary. This simple numbered program works in many classic BASIC versions:

```basic
10 FOR I=1 TO 10
20 PRINT I
30 NEXT I
40 END
```

Enter each numbered line at the BASIC prompt, then type `RUN` and press Enter. It prints the numbers 1 through 10. In many versions, `LIST` displays the program and `NEW` clears it from memory. Save and load commands differ between BASIC versions; check that version's help or documentation before using them.

## More help

- [Apple1-pico source project](https://github.com/coopzone-dc/Apple1-pico)
- [RunCPM Pico SDK project](https://github.com/coopzone-dc/RunCPM_using_pico_sdk)
- [RC2040 source project](https://github.com/coopzone-dc/RC2040)
- [RC2040-ROMWBW source project](https://github.com/coopzone-dc/RC2040-ROMWBW)
- [RomWBW documentation](https://wwarthen.github.io/RomWBW/)
- Read `rc2040/README.md`, `romwbw/readme.md`, and `runcpm/A/0/1STREAD.ME` on the supplied card for details specific to the included files.

## Credits

This bundle brings together separate emulator projects and pre-existing software. The original authors retain credit for their work; the firmware and disk contents may carry different license terms.

- **Apple-1:** The [Apple1-pico project](https://github.com/coopzone-dc/Apple1-pico) provides the Pico emulator and cassette interface. The Woz Monitor, Integer BASIC, and Apple Cassette Interface are based on Steve Wozniak's original Apple-1 software and design.
- **RunCPM:** [RunCPM](https://github.com/MockbaTheBorg/RunCPM) was created by Marcelo Dantas, with testing and contributions from Tom L. Burnett and Krzysztof Klis. The Pico SDK port is maintained in the [RunCPM Pico SDK project](https://github.com/coopzone-dc/RunCPM_using_pico_sdk).
- **RC2040:** The [RC2040 project](https://github.com/coopzone-dc/RC2040) builds on Z80 emulation work by EtchedPixels and software and ROM contributions from Grant Searle, Mitch Lalovic, and Spencer Owen. Guido (guidol70) helped with disk image formats and disk definitions.
- **RomWBW:** The [RC2040-ROMWBW project](https://github.com/coopzone-dc/RC2040-ROMWBW) adapts [RomWBW](https://github.com/wwarthen/RomWBW), created by Wayne Warthen with contributions from the RomWBW and RC2014 communities.

The supplied CP/M utilities, ROMs, disk images, and libraries have their own authors and terms. See the notices and documentation included with each project and on the SD card for further attribution and licensing details.
