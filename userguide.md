# **Pico Emulator — Quick Start & Operating Guide**

**Overview**  
This software is one of four retro computer setups supported on this hardware alongside RunCPM, RC2040, and RC2040-ROMWBW. This firmware emulates a classic Apple-1 computer on the Raspberry Pi Pico (RP2040) and Pico 2 (RP2350), featuring cycle-accurate 1.023 MHz 6502 CPU throttling, USB serial console I/O, SD-card tape and boot image loading, and real-time audio cassette interface support.

**Switching Firmware (.uf2) Apple-1 example.**  
Hold down the BOOTSEL button on the Pi Pico while plugging the USB cable into your computer, then release the button—the Pico will appear as a USB drive (RPI-RP2 or RP2350). Copy the `apple1.uf2` file from the supplied SD card onto this drive; the board will reboot automatically into Apple-1 mode.

# **Apple-1**

# **1.Connecting a Serial Terminal**

Open any serial terminal (PuTTY, Tera Term, minicom, screen, or tio) on the Pico's USB serial port. Because the emulator waits for a USB CDC host connection before booting, the welcome banner appears immediately once your terminal connects, along with a line for each AUTO-flagged tape image loaded into RAM:

```
APPLE-1 ON PICO   (CTRL-] = RESET)
AUTOLOAD: BASIC.DAT (E000.EFFF)
```

* **Reset Key (Ctrl-\]):** Acts as the Apple-1 hardware RESET button. Clears the 6821 PIA registers, resets the 6502 CPU vector to \$FF00 (Woz Monitor), flashes the LED once, and preserves all RAM contents (including BASIC and any other autoloaded images).  
* **Uppercase Conversion:** Lowercase letters typed on a modern keyboard are automatically converted to uppercase to match the Apple-1's ASCII character set.  
* **Backspace / Delete:** Both Backspace (0x08) and DEL (0x7F) map to the Apple-1 rubout character (\_).

# **2\. Woz Monitor Quick Reference (\$FF00)**

Upon boot or reset, the Woz Monitor displays a `\` prompt:

| Command | Example | Description |
| :---- | :---- | :---- |
| ADDR | FF00 | Examine a single byte at \$FF00 |
| START.END | E000.E01F | Dump memory range in hex |
| ADDR: BYTE ... | 0300: A9 41 20 EF FF 00 | Deposit bytes starting at \$0300 |
| ADDR R | E000R | Execute 6502 code starting at \$E000 (launches BASIC) |
| C100R | C100R | Enter the Apple Cassette Interface (\* prompt; see CASSETTE.md) |

# **3\. Setting Up & Running Apple-1 Integer BASIC (\$E000)**

Note: a version of Basic is already on the sd-card and autoloads, you only need to do this if you have a specific ROM image you want to try.

To load Integer BASIC automatically at boot:

1. Copy the 4,096-byte binary image to `/apple1/tape/BASIC.DAT` on the SD card and create `/apple1/tape/BASIC.MAP` containing:

```
AUTO
E000.EFFF
```

(Alternatively, load BASIC into \$E000–\$EFFF via physical cassette or Woz Monitor hex dump and save it directly from the emulator, enter C100R to reach the SDcard/Tape software, then `*E000.EFFFW BASIC.DAT AUTO`.)  
2\. Type `E000R` at the `\` prompt to cold-start Integer BASIC (`>` prompt).  
3\. If you press Ctrl-\] to return to the Woz Monitor, type `E2B3R` to warm-start BASIC without erasing your program in RAM.

# **4\. System Memory Map**

| Address Range | Page Kind | Size | Description |
| :---- | :---- | :---- | :---- |
| \$0000 – \$BFFF | K\_RAM | 48 KB | Contiguous user RAM (Zero Page \$00, Stack \$01, Monitor Buffer \$0200) |
| \$C000 – \$C0FF | K\_ACI | 256 B | Cassette I/O space (\$C0F0 \= ACI\_TRAP\_ADDR firmware hook) |
| \$C100 – \$C1FF | K\_ROM | 256 B | Emulated Apple Cassette Interface ROM (aci\_rom.h) |
| \$C200 – \$CFFF | K\_RAM | 3.5 KB | Contiguous user RAM |
| \$D000 – \$D0FF | K\_PIA | 256 B | Motorola 6821 PIA (\$D010–\$D013 keyboard & display I/O) |
| \$D100 – \$DFFF | K\_RAM | 3.75 KB | Contiguous user RAM |
| \$E000 – \$EFFF | K\_RAM | 4 KB | Read/write RAM (e.g., Integer BASIC autoloaded from \<APPLE1\_ROOT\>/tape) |
| \$F000 – \$FEFF | K\_RAM | 3.75 KB | Contiguous user RAM (available for Krusader or custom tape images) |
| \$FF00 – \$FFFF | K\_ROM | 256 B | Steve Wozniak's Woz Monitor ROM (wozmon.h) |

Info:  
Emulator page, [https\://github.com/coopzone-dc/Apple1-pico](https://github.com/coopzone-dc/Apple1-pico)  
Google search for apple1 etc gets lots of info

# **RunCPM on Pico — Quick Start & Operating Guide**

**Overview:** RunCPM is a Z80 CP/M 8-bit emulator for the Raspberry Pi Pico (built on pico-sdk 2.3+) that emulates Digital Research CP/M as closely as possible, allowing you to run classic software such as WordStar, dBase II, and Microsoft BASIC (mBasic) using standard folders on the SD card rather than disk images.

**Switching Firmware (.uf2):** Hold down the BOOTSEL button on the Pi Pico while plugging the USB cable into your computer, then release the button—the Pico will appear as a USB drive (RPI-RP2 or RP2350). Copy the RunCPM .uf2 file from the supplied SD card onto this drive; the board will reboot automatically into RunCPM mode.

# **1\. SD Card Drive & User Area Structure**

Your supplied SD card comes pre-configured with the master CP/M environment ready to use. RunCPM maps CP/M drives and user areas directly to folders on the SD card:

* **Drives (`A:` to `P:`):** Subfolders named `A`, `B`, `C`, up to `P` represent the 16 supported CP/M disk drives.  
* **User Areas (`0` to `15`):** Inside each drive folder, subfolders `0`–`9` and `A`–`F` (for user areas 10–15) store files for each user area. Folder `A/0` contains the master `A.ZIP` boot environment. Switching user areas inside CP/M creates new subfolders automatically as needed.  
* **Adding/Removing Drives:** Run the built-in `FORMAT` utility inside CP/M to create new drive folders safely (it will not overwrite existing drives). To delete a drive folder, remove it from the SD card on a host computer.

# **2\. Included Utilities & Software**

The pre-loaded `A:` drive (`A.ZIP` distribution) includes the core Digital Research CP/M environment plus essential tools (see `1STREAD.ME` for the full list):

* **`Z80ASM`:** Powerful Z80 assembler that outputs `.COM` executables directly.  
* **`FORMAT`:** Safely initializes new drive subfolders (`B:` through `P:`).  
* **`EXIT`:** Cleanly terminates RunCPM execution.  
* **CCP Source & `.SUB` Scripts:** Full source code and `SUBMIT` scripts for rebuilding Console Command Processors and utilities.

# **3\. Console Command Processors (CCPs)**

By default, RunCPM uses its built-in internal CCP (`CCP_INTERNAL`). It also supports external binary CCPs (provided in 60K and 64K variants): `CCP-DR` (Digital Research), `CCP-CCPZ`, `CCP-ZCP2` (ZCPR2), `CCP-ZCP3` (ZCPR3), and `CCP-Z80`.

* **Switching CCPs (Source Rebuild):** Select only one `#define` (e.g., `#define CCP_DR`) in `globals.h`, copy the matching 60K/64K binary from the `CCP` folder alongside your `A` folder, and recompile the firmware.  
* **SUBMIT Note for `CCP-Z80`:** `CCP-Z80` expects `$$$.SUB` on the currently logged drive/user—use `SUBMITD.COM` instead of `SUBMIT.COM` when running batch jobs.

# **4\. Automation & Printing**

* **Auto-Start (`AUTOEXEC.TXT`):** Place a single-line text file named `AUTOEXEC.TXT` (up to 125 characters) in the RunCPM root folder to automatically execute a CP/M command on boot or CCP warm restart (configurable in `globals.h`).  
* **Virtual Printing (`PUN:` & `LST:`):** Printing to `PUN:` or `LST:` creates `PUN.TXT` and `LST.TXT` inside `A/0`, which can be transferred to your PC via XMODEM for physical printing. Files remain open during the session; erase them in CP/M to start a fresh print file.

Ref:  
The emulator: [https\://github.com/coopzone-dc/RunCPM\_using\_pico\_sdk](https://github.com/coopzone-dc/RunCPM_using_pico_sdk)  
Runcpm main site, [https\://github.com/MockbaTheBorg/RunCPM](https://github.com/MockbaTheBorg/RunCPM)  
Google search for cp/m software for programs etc.

# **RC2040 on Pico — Quick Start & Operating Guide**

**Overview**  
The RC2040 emulates an RC2014 Z80 computer kit with CP/M-80 on the Raspberry Pi Pico, running stock RC2014 ROM images (excluding RomWBW) that provide the Small Computer Monitor (SCM) and ROM-based Microsoft BASIC, while using the same FFS Python transfer software as the SD-card RC2014 kit.

Switching Firmware (.uf2)  
Hold down the BOOTSEL button on the Pi Pico while plugging the USB cable into your computer, then release the button—the Pico will appear as a USB drive (RPI-RP2 or RP2350). Copy the rc2040.uf2 file from the supplied SD card onto this drive; the board will reboot automatically into RC2040 mode.

# **1\. Small Computer Monitor (SCM) & Booting Environments**

In SCM, commands are entered at the asterisk prompt (`*`), are not case-sensitive, and use hexadecimal addresses:

* **Check ROM Apps (`*DIR` / `*HELP` / `*?`):** Lists available programs and commands stored in the active ROM image.  
* **Cold Start BASIC (`*BASIC`):** Launches Microsoft BASIC (press Enter at `Memory top?` to use all available RAM).  
* **Warm Start BASIC (`*WBASIC`):** Re-enters BASIC after a reset without wiping your program in RAM.  
* **Boot CP/M (`*CPM`):** Loads CP/M-80 from the SD card and switches to the `A>` prompt.

# **2\. Inspecting & Editing Memory**

* **View Memory (`*M 8000`):** Displays a hex and ASCII dump starting at `$8000` (press `M` again to continue).  
* **Edit Bytes (`*E 8000`):** Edits RAM byte-by-byte from `$8000`—enter a two-digit hex value and press Enter to overwrite, press Space to skip to the next byte, or press Enter on a blank prompt to exit.  
* **Fill Memory (`*FILL 8000 80FF 00`):** Fills a block of memory from `$8000` to `$80FF` with `00`.

# **3\. Assembling, Debugging & Hardware I/O**

* **Inline Z80 Assembler (`*A 8000`) & Disassembler (`*D 8000`):** Enter Z80 instructions directly at `$8000` (blank line exits) or disassemble hex bytes back into mnemonics.  
* **Run (`*G 8000`) & Step (`*S 8000`):** Execute code at `$8000` (returns to `*` on `RET`), or single-step one instruction at a time while viewing CPU registers and flags.  
* **Breakpoints (`*B 8005`) & Registers (`*R`):** Halt execution at `$8005` (`*B` alone clears it), inspect registers, or modify one (e.g., `*R HL 1234`).  
* **I/O Ports & Devices (`*I 80`, `*O 00 FF`, `*DEVICES`):** Read input ports, write bytes to output ports, or list detected serial and storage interfaces.

# **4\. Quick Command Reference**

| Command | Example | Action |
| :---- | :---- | :---- |
| ? or HELP | \*HELP | Lists all commands supported by your active ROM build |
| A | \*A 8000 | Starts the inline Z80 assembler at \$8000 |
| D | \*D 8000 | Disassembles memory starting at \$8000 |
| M | \*M 8000 | Displays a hex/ASCII memory dump from \$8000 |
| E | \*E 8000 | Edits memory byte-by-byte starting at \$8000 |
| G | \*G 8000 | Executes machine code starting at \$8000 |
| S | \*S 8000 | Steps through code one instruction at a time |
| B | \*B 8004 | Sets a debugging breakpoint at \$8004 |
| R | \*R | Displays CPU registers and flags |
| BASIC / CPM | \*CPM | Launches BASIC or boots CP/M (if present in your ROM), it’s the original cp/m supplied on the RC2014 project. See SCM documentation for how copy using the [Download.com](http://Download.com) programme |

*Tip: You can paste standard Intel HEX files directly into your serial terminal at the `*` prompt—SCM detects the incoming stream and loads it straight into RAM.*

*Useful links:*  
*Emulator: [https\://github.com/coopzone-dc/RC2040](https://github.com/coopzone-dc/RC2040)*  
*SCM authors web site: [https\://smallcomputercentral.com/](https://smallcomputercentral.com/) look under documentation.*  
*General google search gets lots of info.*

# **ROMWBW on Pico — Quick Start & Operating Guide**

# **Note:** This emulation is slower than the others, it is still usable but very slow. This is because it uses the external memory chip on the pico board, it has to do a lot of work. I would treat it more like a reference work than fully usable.

**Overview**  
ROMWBW runs Wayne Warthen's open-source RomWBW firmware and Z80 / CP/M-80 software suite (including Forth, BASIC, and system utilities) on a Raspberry Pi Pico or Pico 2\. This build stores its files in a dedicated subfolder on the supplied SD card rather than the root directory, allowing RC2040 and RC2040-ROMWBW to coexist on the same SD card without swapping cards.

**Switching Firmware (.uf2)**  
Hold down the BOOTSEL button on the Pi Pico while plugging the USB cable into your computer, then release the button—the Pico will appear as a USB drive (RPI-RP2 or RP2350). Copy the rc2040-romwbw.uf2 file from the supplied SD card onto this drive; the board will reboot automatically into RomWBW mode.

# **1\. Connecting & Booting Up**

* **Serial Terminal Setup:** Open a terminal program (Tera Term, PuTTY, minicom, or CoolTerm) on the Pico's USB serial port at **115200 baud, 8N1** (8 data bits, no parity, 1 stop bit), with RTS/CTS flow control enabled if required by your terminal.  
* **Boot Loader Prompt (`Boot [H=Help]:`):** Upon power-on or reset, RomWBW displays a startup banner showing CPU speed, memory size, and detected storage units, stopping at `Boot [H=Help]:`. Press `H` and Enter at any time to list all single-letter commands supported by your build.

# **2\. Booting Operating Systems (CP/M & Z-System)**

* **Boot from ROM (`C` or `Z`):** Type `C` at the boot prompt to launch **CP/M 2.2**, or `Z` to launch **Z-System**.  
* **Virtual Drives (`A:` and `B:`):** When booting from ROM, you arrive at the `B>` prompt. Drive `B:` is the read-only ROM disk packed with utilities (`DIR`, `PIP.COM`, `FDISK80.COM`), while Drive `A:` is a temporary RAM disk whose contents clear on power-off.  
* **Boot from SD Card (`D`):** Type `D` at the boot prompt to list numbered disk units, then enter the unit number (typically `2` for the first SD/CF slot) to boot from persistent storage.

# **3\. Starting BASIC**

* **Standalone ROM BASIC (`B` or `T`):** At the `Boot [H=Help]:` prompt, type `B` for **Nascom 8K BASIC** or `T` for **Tasty BASIC** (runs directly from ROM without disk save support; type `BYE` to return to the boot loader).  
* **CP/M Disk BASIC (`MBASIC`):** Boot into CP/M (`C`), then type `MBASIC` at the  prompt to launch Microsoft BASIC with full `.BAS` file save/load support on RAM or SD storage. Type `SYSTEM` to exit back to CP/M.

# **4\. ROM Debug Monitor & Quick Command Reference**

Type `M` at the `Boot [H=Help]:` prompt to enter the built-in debug monitor (`H` or `?` displays help inside the monitor):

| Command | Location | Action |
| :---- | :---- | :---- |
| H or ? | Boot / Monitor | Displays available commands for the current mode |
| C / Z | Boot Prompt | Boots CP/M 2.2 (`C`) or Z-System (`Z`) from ROM |
| D | Boot Prompt | Lists numbered storage units to boot from SD/CF disk |
| B / T | Boot Prompt | Starts standalone Nascom 8K BASIC (`B`) or Tasty BASIC (`T`) |
| M | Boot Prompt | Enters the built-in ROM Debug Monitor |
| D / E | Monitor | Dumps memory ranges (`D`) or edits bytes in RAM (`E`) |
| G / L | Monitor | Executes code at hex address (`G`) or loads Intel HEX (`L`) |
| B | Monitor | Reboots back to the main RomWBW boot loader |

See:  
For the emulator, [https\://github.com/coopzone-dc/RC2040-ROMWBW](https://github.com/coopzone-dc/RC2040-ROMWBW)  
For ROMWBW, [https\://wwarthen.github.io/RomWBW/](https://wwarthen.github.io/RomWBW/)  
Searches on google will gets lots of info.  
