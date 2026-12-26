---
title: KernalKompiler
description: The assembler included in Kernal Studio. It turns an assembly source into a program, with nothing to install.
lead: The assembler included in Kernal Studio. It turns a `.asm` source into a program, with nothing to install.
menu: { main: { weight: 30 } }
---

## A first program {#first-program}

This one turns the border and the background black:

```asm
* = $0801 "BASIC stub"
        .word next      // address of the next BASIC line
        .word 10        // line number
        .byte $9e       // SYS
        .text "2064"    // $0810 in decimal
        .byte 0         // end of the line
next:   .word 0         // end of the BASIC program

* = $0810 "Program"
start:  lda #0
        sta $d020       // border
        sta $d021       // background
        rts
```

The first part is a one-line BASIC program, `10 SYS 2064`. It lets `RUN` start the machine code. A new assembly project already contains it.

## What it accepts {#language}

- All the instructions of the 6510, illegal opcodes included.
- Constants, labels, data, and text in several encodings.
- Binary files and other sources, imported where you want.
- Conditional assembly with `#if`. The source can tell which machine it is built for, and whether it is PAL or NTSC.

What is written is what ends up in memory, byte for byte.

## Clear errors {#errors}

An error says what is wrong and where, and is underlined in the editor. A value too large for its instruction is reported, never cut in silence. If one error remains, no program is produced.

## And Kick Assembler? {#kick-assembler}

[Kick Assembler](https://www.theweb.dk/KickAssembler/) goes much further, and Kernal Studio works with it too:

| | KernalKompiler | Kick Assembler |
|---|---|---|
| Installation | included | Java and `KickAss.jar` |
| Instructions, labels, data, imports | yes | yes |
| `#if` conditions | yes | yes |
| Macros, loops, functions, scripts | no | yes |

Each project chooses its own. What KernalKompiler accepts is also valid for Kick Assembler and gives the same bytes: a project can start with the first and move to the second without rewriting.

The complete manual of the language is in the application, in the [documentation]({{< doc "documentation" >}}).
