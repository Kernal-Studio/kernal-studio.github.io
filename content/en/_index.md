---
title: Kernal Studio
description: Desktop application for making programs for the Commodore 64, Commodore 128, Commodore 16 and Plus/4. Code, graphics, music, emulator and debugger in one window.
hero:
  kicker: Commodore 64 · Commodore 128 · Commodore 16 · Plus/4
  title: Make a Commodore program <em>from the first line to the disk</em>
  lead: Write assembly or BASIC, draw the graphics, compose the music, then run and debug the result. All in one application, with nothing else to install to build a program.
  note: Free and open source. Linux, Windows and macOS. In English and French.
  shot: main-window
  caption: The files on the left, the source in the middle, the screen of the C64 and its processor on the right
cards:
  title: Everything in one window
  items:
    - { title: Write, page: /features, anchor: editor, text: "Assembly and BASIC in colour, folding, go to definition, search in the whole project, help on hover." }
    - { title: Build, page: /features, anchor: building, text: "One key builds and runs. The assembler is included, and BASIC is checked before it runs." }
    - { title: Run, page: /emulator, text: "Four machines, with disk drive, datasette, cartridges, joysticks, mouse and paddles." }
    - { title: Debug, page: /features, anchor: debugger, text: "Breakpoints, steps, watches and memory, in assembly and in BASIC. And a key to go back in time." }
    - { title: Draw, page: /features, anchor: graphics, text: "Editors for sprites, fonts and pictures, which write the source to import." }
    - { title: Compose, page: /features, anchor: music, text: "A three-voice SID tracker, with its player and sound effects for your program." }
    - { title: Distribute, page: /features, anchor: building, text: "The build can also make a disk, a tape, and a cartridge for the C64." }
    - { title: Keep the history, page: /features, anchor: git, text: "Commit, push, change branch and see what changed without leaving the code." }
    - { title: Look it up, page: /features, anchor: documentation, text: "Manuals of the machines and of their chips next to the code. F1 opens the right page." }
highlights:
  - title: See what the machine does
    text: |
      The program stops where you ask, and everything can be read: registers, memory, stack, the sprites being used, each voice of the SID.

      Gone too far? Hold **Ctrl+Shift+Backspace** to go back up to 10 seconds.
    shot: debugger
    caption: Stopped at a breakpoint
    page: /features
    anchor: debugger
    link: The debugger
  - title: Graphics and music are part of the project
    text: |
      Sprites, fonts, pictures and songs open in tabs like any other file. At each save, they can write the assembly source and the data that your program imports.
    shot: sprites
    caption: The sprite editor
    page: /features
    anchor: graphics
    link: The editors
machines:
  title: Four machines
  items:
    - { name: Commodore 64, text: "PAL and NTSC, down to the cycle: raster effects, open borders, sprite tricks." }
    - { name: Commodore 128, text: "128 KB, BASIC 7.0, fast mode, 40 and 80-column screens, C64 mode." }
    - { name: Commodore 16, text: "BASIC 3.5, with 16, 32 or 64 KB." }
    - { name: Plus/4, text: "BASIC 3.5, 64 KB, and its built-in programs." }
notice:
  title: To play, use VICE
  text: |
    The emulator in Kernal Studio is there to test the programs you write. It was generated entirely by AI, then adjusted by comparing its results with those of [VICE](https://vice-emu.sourceforge.io/), the reference emulator for Commodore machines.

    To play games or emulate a Commodore, use VICE, and please support its team: without their work, done by hand, this emulator would not be what it is.
---
