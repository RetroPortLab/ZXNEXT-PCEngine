# PCENext: PC Engine / TurboGrafx-16 for the ZX Spectrum Next KS3

PCENext turns a ZX Spectrum Next KS3 (board Issue 5) into a PC Engine. It is
a port of MiSTer's TurboGrafx16 core (Gregory Estrade's FPGAPCE, rewritten by
srg320), by Mike Cottrell. This is version 0.3: **HuCards, CD-ROM² and SuperGrafx**.

There are two cores, because one FPGA can't hold the CD unit and the
SuperGrafx's second video chip at once:

| Core | Folder | Plays |
| --- | --- | --- |
| PC Engine | `machines/pcengine` | HuCards and CD-ROM² / Super CD-ROM² / Arcade Card games |
| SuperGrafx | `machines/supergrafx` | HuCards, and the SuperGrafx games (`.sgx`) |

| | |
| --- | --- |
| Console | HuC6280 at 7.16 MHz, VDC, VCE, PSG sound |
| Games | HuCards (`.pce`) up to 4 MB, with the 384K/768K and Street Fighter II mappers; US TurboGrafx dumps are decoded automatically |
| CD | CD-ROM², Super CD-ROM² and Arcade Card games as `.cue` + `.bin`, with CD audio, ADPCM and backup RAM saves |
| Video | HDMI at 1280 x 720 (default) or 720 x 480, 60 Hz, with sound; VGA at 31 kHz, or 15 kHz RGB for SCART; scanlines |
| Controls | Two Next joystick ports (Atari 2-button sticks or Mega Drive pads), multitap, Next keyboard, PS/2 keyboard |

Not yet: `.chd` CD images (convert them with
`chdman extractcd -i game.chd -o game.cue`).

## Install

1. Copy the `machines/pcengine` and `machines/supergrafx` folders (`core3.bit`, `core.cfg`, `core.nxi` in each) to `/machines/` on the Next's SD card. The picture is the original white PC Engine; for a PC Engine Duo instead, rename `core_duo.nxi` to `core.nxi`.
2. Put your HuCard images in `/pce/` (subfolders are fine).
3. For CD games: put a System Card in `/pce/` as `syscard3.pce` or `cd_bios.rom`
   (System Card 3.0 runs CD-ROM² and Super CD-ROM² games; a `cd_bios.rom` next to
   a game's `.cue` is used for that game instead). Put each game's `.cue` and
   `.bin` files together anywhere on the card. Saves go next to the `.cue` as
   `<game>.sav` (the same 2 KB format as MiSTer's).
4. SuperGrafx games: name them `.sgx` (a `.pce` always runs as a plain PC Engine) and start them on the **SuperGrafx** core.
5. On the Next's cores screen, choose **PC Engine** or **SuperGrafx** and flash it (**Update** when replacing an older version).

The menu opens at power-on (or the last HuCard starts straight away, see below).

## Controls

| | Next joystick (2-button) | Mega Drive pad | Keyboard |
| --- | --- | --- | --- |
| D-pad | stick | D-pad | cursor keys |
| I | fire 1 | B | X |
| II | fire 2 | C | Z |
| Run | fire 1 + fire 2 together | Start | Return |
| Select | | A | Space or Tab |

Player 1 is the Next's right joystick port (swap it in the menu). Mega Drive
pads need **Mega Drive pads: on** in the menu.

The menu: the Next's **Drive** button, **Extend + Enter**, or **F12** on a PS/2
keyboard. In the menu a joystick works too (fire 1 = choose, fire 2 = back).
**NMI** resets the console; holding the Next's **Reset** for 2 seconds goes
back to NextZXOS.

## Menu

| Line | |
| --- | --- |
| Game | Choose a `.pce` / `.sgx` HuCard or a `.cue` CD |
| Reset console | |
| Multitap | 5 pads (two of them on the Next's ports); off for games that dislike it |
| Mega Drive pads | Scan Mega Drive pads (A = Select, Start = Run) |
| Fire 1+2 | Run, or both buttons as themselves |
| Player 1 | Right or left joystick port |
| Scanlines | off, 25 %, 50 %, 75 % |
| Picture top | Which PC Engine line is the top of the 480p picture |
| HDMI audio | off sends plain DVI, for screens that dislike HDMI |
| HDMI video | 720p (1280x720, 60 Hz, each line tripled, 4:3 in the middle; the default) or 480p (720x480, 60 Hz). In 720p the VGA connector is off: pick 480p for a VGA monitor. In 15 kHz RGB mode HDMI is always 480p |
| Arcade Card | The Arcade Card's 2 MB for the games that use it (PC Engine core) |
| CD seek time | real (as the drive) or none (faster loading) (PC Engine core) |
| Start last game | At power-on, start the last game without the menu |

The `/pce` folder can be on either of the Next's SD cards: the core uses SD0
if it has `/pce`, otherwise SD1, and the top of a card's file list shows the
other card as a folder. The VGA connector follows the Next's own setting
(`scandoubler=0` in `/machines/next/config.ini`, on either card): 15 kHz RGB
for SCART, otherwise 31 kHz.

Settings are saved in `/pce/pcenext.cfg` (SuperGrafx core: `/pce/pcenext_sgx.cfg`).

## Building (Windows)

Needs AMD Vivado (the free edition covers the XC7A35T). The menu firmware
comes ready-built in `fw/fw.hex`.

```
cd C:/pcenext/vivado
source build.tcl
```

The core is `vivado\build\pcenext.bit`: copy it to `/machines/pcengine/core3.bit`.

The SuperGrafx core, in the same Tcl shell:

```
set argv sgx
source build.tcl
```

It is `vivado\build_sgx\pcenext_sgx.bit`: copy it to `/machines/supergrafx/core3.bit`.
(`set argv ""` before the next `source build.tcl` builds the PC Engine core again.)

## For developers

```
rtl/        MiSTer's TurboGrafx16 core (VHDL).  PCENext changes, all marked:
            inferred RAMs and FIFOs instead of Altera's (dpram.vhd, cd/*_FIFO.vhd,
            init files from tools/mif2hex.py), pce_top generics CD_SUPPORT,
            AC_SUPPORT, POP_RAM, SGX_SUPPORT and RAM_EXT, 8 KB main RAM without SuperGrafx,
            the PSG volume table as gain x level (no block RAM), latch-free
            ALU defaults, psg.vhd's channel array split per process, two
            aggregate/length fixes, the CD's ADPCM RAM moved out to SRAM, CD
            FIFOs on block RAM (cd/fwft_fifo.vhd)
next/       Next side: top level, MMCM clocks, SRAM, pads, 480p video + OSD + HDMI,
            the PicoRV32 control CPU (from AmigaNext)
fw/         control CPU firmware (make: PC Engine core, fw.hex; make SGX=1:
            SuperGrafx core, fw_sgx.hex): SD card, HuCard and System Card loader, menu,
            keyboard, and the CD drive (pcecd.c, ported from Main_MiSTer)
sim/        Verilator simulation: sim/build.sh runs a test HuCard (sim/testrom.py)
            from an SD image and writes frames (VDC tiles, pad read-back);
            sim/cd_test.sh boots a System Card and a .cue
tools/      pce_verilog.sh (VHDL -> Verilog with GHDL, for Verilator),
            mif2hex.py, mknxi.py and draw_pce.py / draw_pce_duo.py (the cores screen pictures: the original PC Engine, and a Duo as core_duo.nxi)
vivado/     build.tcl, pcenext_ks3.xdc
```

How the video works: a PC Engine line lasts exactly two 480p lines because
both clocks come from one MMCM VCO (clk_sys = VCO/22, pixel clock = VCO/35),
so each line goes through a 4-line buffer and is shown twice, sampled at one
per 3 clk_sys (720 samples per line). The 480p frame is re-aligned to the PC
Engine frame once per frame. In 720p
the output runs from a second pixel clock (74.02 MHz, a PLL after the MMCM,
switched with a BUFGMUX); each PC Engine line is shown three times and its
720 samples spread over 960 pixels. 720p falls up to ~15 PC Engine lines
behind the console by the bottom of the picture, so the line buffer holds 16
lines (three block RAMs); the frame is re-aligned once a frame as in 480p,
with the frame's measured clocks shared out over 750 lines. The HDMI
serialisers are OSERDESE2s, for both modes.

SRAM (4 MB): HuCards at 0. In CD mode the Arcade Card's 2 MB at 0, CD RAM and
Super CD RAM at 0x200000, the System Card at 0x300000 and the ADPCM RAM at
0x340000. The SuperGrafx core has no CD unit; its 32 KB work RAM (block RAM
in the PC Engine core) is in SRAM at 0x3F8000, through the CD RAM port, so
the second VDC's 64 KB VRAM fits in block RAM. The firmware answers the CD unit's SCSI commands as Main_MiSTer
does on MiSTer's ARM, through registers 0x20-0x25 of the control CPU.

GPL-3.0, as the TurboGrafx16 core.
