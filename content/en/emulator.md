---
title: Emulator
description: The machines emulated by Kernal Studio, their disk drives, tapes, cartridges and controllers, snapshots and recording, and the limits.
lead: Four machines to try your programs on, with what plugs into them.
type: tour
menu: { main: { weight: 20 } }
---

{{% feature shot="plus4" caption="A BASIC program on a Plus/4" doc="emulator" %}}
## Machines {#machines}

- **Commodore 64**, PAL and NTSC, down to the cycle: raster effects, open borders, sprite tricks.
- **Commodore 128**: 128 KB, BASIC 7.0, fast mode, 40 and 80-column screens, C64 mode.
- **Commodore 16**: BASIC 3.5, with 16, 32 or 64 KB.
- **Plus/4**: BASIC 3.5, 64 KB, built-in programs.

The SID is a 6581 or an 8580, the VIC-II that of the first C64 or of the C64C. Warp mode runs as fast as the computer allows.

The screen can fill the monitor, with a **CRT effect** if wanted: scanlines, curvature and color bleed, all adjustable.
{{% /feature %}}

{{% feature shot="drive-menu" caption="The commands of the disk drive" doc="media" %}}
## Disks, tapes and cartridges {#media}

- **1541 disk drive** that behaves like the real one, fast loaders included, and 1551 for the C16 and Plus/4. Disks in D64 and G64.
- **Datasette** with all its keys and its counter. Tapes in TAP and T64, recording included.
- **Cartridges** in CRT, for the C64 and C128: standard ones, Simons' BASIC, Ocean, Epyx FastLoad, Magic Desk, EasyFlash.
- **Freezer cartridges**, with their freeze and reset buttons: Action Replay, Retro Replay, Nordic Power, Atomic Power, Final Cartridge I and III, KCS Power, Super Snapshot V5, Freeze Frame.

What a program writes is kept in a file only when you save it.
{{% /feature %}}

{{% feature shot="joystick" caption="The Joystick panel" doc="emulator#joysticks" %}}
## Keyboard and controllers {#controllers}

- **PC keyboard**, by character or by position as on the real machine, and an on-screen keyboard with the graphic symbols.
- **Joysticks** on both ports, with the keyboard, a gamepad or the on-screen stick, and autofire.
- **1351 mouse, paddles and light pen** on the C64 and C128, with the PC mouse.

Each project remembers what is plugged in.
{{% /feature %}}

{{% feature shot="snapshots" caption="The snapshots of a project" doc="snapshots" %}}
## Snapshots and recording {#snapshots}

- **Rewind** by up to 10 seconds, by holding a key.
- **Ten quick slots**, and named snapshots kept with their picture.
- **VICE snapshots** (`.vsf`) of the C64, to read and write.
- **Screenshots** as PNG, and **video** with its sound as MP4, or as an animated GIF.
{{% /feature %}}

{{% feature %}}
## What it is for {#purpose}

This emulator is there to test the programs you write. It was generated entirely by AI. All its adjustments were made by comparing its results with those of [VICE](https://vice-emu.sourceforge.io/), the reference emulator for Commodore machines: instructions, pictures and sound.

**To play games or emulate a Commodore, use VICE**, and please support its team. They did an incredible job, by hand.

A program that works in VICE and not here is a bug: [report it]({{< project >}}/issues), without attaching ROMs or copyrighted programs.
{{% /feature %}}

{{% feature %}}
## Limits {#limits}

- **ROMs of the machines**: not supplied, for legal reasons. Give the location of yours in the settings.
- **C16 and Plus/4**: effects that change the display in the middle of a line are not shown.
- **C128**: no CP/M and no 1571 drive.
- **Disk drive**: one only, as device 8.
- **Cartridges**: a few freezers are not supported (Super Snapshot V4, Final Cartridge Plus, Expert, Magic Formel).
{{% /feature %}}
