---
title: Features
description: What Kernal Studio does - projects, code editor, builds, debugger, graphics and music editors, Git and documentation.
lead: What the application does, from the empty project to the finished disk. The machines and what plugs into them are on [the page of the emulator](/emulator/).
type: tour
aliases: [/ide/]
menu: { main: { weight: 10 } }
---

{{% feature shot="new-project" caption="A new project" doc="projects" %}}
## Projects {#projects}

- **A new project**, in assembly or BASIC, starts with a small program ready to run. Any existing folder can be opened too.
- **Its settings** follow it: machine, assembler, PAL or NTSC, SID model, disk drive.
- **Files** are created, renamed, moved and deleted in their panel. Moving one corrects the imports of the assembler sources.
- **Everything comes back** at the next start: tabs, split views, cursors, folded blocks. Even unsaved changes, after a crash.
{{% /feature %}}

{{% feature shot="hover-help" caption="Help on an instruction" doc="editor" %}}
## Code editor {#editor}

- **Colours** for assembly, illegal opcodes, 65C02 and DTV included, and for BASIC V2, 7.0 and 3.5.
- **Help on hover**: what an instruction does, its flags, its modes, its bytes and cycles.
- **Go to the definition** of a label, a constant, a macro or a BASIC line, and come back.
- **Find and replace** in the file or in the project, with a preview.
- **Completion** of instructions, BASIC keywords and the names of the whole project.
- **Split view**, folding, automatic indentation.
{{% /feature %}}

{{% feature shot="build-errors" caption="An unknown symbol, found by the assembler" doc="building" %}}
## Building {#building}

- **F5** builds and runs, F7 only builds. Errors and warnings are underlined in the editor, with the message under the mouse.
- **[KernalKompiler](/kernalkompiler/)**, the assembler, is included. Kick Assembler can be used for projects that need macros, loops and scripts, 64tass for sources in the Turbo Assembler syntax, and ACME for sources in its own; all three are installed separately.
- **BASIC is checked** before it runs: syntax, types, missing lines, and traps such as a keyword hidden in the name of a variable.
- **Disk, tape or cartridge**: the build can also make the D64, the TAP or, for the C64, the CRT to distribute.
{{% /feature %}}

{{% feature shot="debugger" caption="Source, screen, processor, memory and watches" doc="debugger" %}}
## Debugger {#debugger}

- **Step by step** into, over or out, up to the cursor, in assembly. Line by line in BASIC.
- **Breakpoints** on a line, an address or a memory area, with a condition and a number of passes to ignore.
- **Memory** that can be edited, with the documented zones of the C64 in colour, and **watches** for values, expressions and BASIC variables.
- **The chips**: voices of the SID with an oscilloscope, memory used by the VIC-II, state of the TED.
- **The 1541 too**: the program of the disk drive has its own breakpoints and steps.
- **The past**: the last 1,000 instructions, and a rewind of up to 10 seconds.
{{% /feature %}}

{{% feature shot="bitmap" caption="The bitmap editor" doc="graphics" %}}
## Sprites, fonts and pictures {#graphics}

- **Sprites**, high resolution or multicolour, with an animated preview.
- **Fonts** of 1 to 256 characters, drawn from nothing or from the characters of the C64, with a preview of your own text.
- **Pictures**, high resolution or multicolour, with line, rectangle, ellipse, fill, dithering, and a choice when a cell would get too many colours.
- **Imports** from PNG, binary files, `.64c`, Art Studio, Doodle and Koala Painter.
- **Exports** as assembly source and binary data, at each save if wanted.
{{% /feature %}}

{{% feature shot="music" caption="The music editor" doc="music" %}}
## Music {#music}

- **A three-voice tracker**, with notes played on the PC keyboard and heard as you type.
- **Instruments** with envelope, waveforms, pulse width, vibrato, filter and arpeggios. Six are ready to use.
- **32 sound effects** to play over the music.
- **The same pitch and tempo** on PAL and NTSC machines.
- **Exported with its player**, ready to be called by your program, or as a `.sid` file.
{{% /feature %}}

{{% feature shot="git-panel" caption="The former text of a line, shown from the margin" doc="git" %}}
## Git {#git}

- **Create** a repository, create and switch branches, choose the files, commit and push.
- **Changes** show in the margin, in the tabs and in the list of files. A click brings back the former text.
{{% /feature %}}

{{% feature shot="documentation" caption="A page of the VIC-II manual" doc="documentation" %}}
## Documentation {#documentation}

- **Free manuals**, in English and French: this application, BASIC, KernalKompiler, the memory and the chips of the C64, the KERNAL, peripherals and file formats, the C128, the C16 and the Plus/4, the 6510 and its relatives.
- **In tabs**, next to the code, with contents, search and links. F1 opens the page of the instruction under the cursor.
- **Your own**: other documents can be imported as documentation packs.
{{% /feature %}}

{{% feature shot="search" caption="Search everywhere" doc="interface" %}}
## Interface {#interface}

- **Ctrl+Space** searches the commands, the code and the documentation in one box.
- **Panels** go left, right, below, or in their own window. Two layouts, Editing and Debugging, follow what the program does.
- **Dark or light**, with your accent colour, your fonts, and editor themes to customise.
- **In English or French**, as the system or as you choose.
{{% /feature %}}

{{% feature %}}
## What is missing {#limits}

- **Git**: no pull or merge.
- **Emulator**: see [its limits](/emulator/#limits).
{{% /feature %}}
