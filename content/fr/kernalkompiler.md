---
title: KernalKompiler
description: L’assembleur inclus dans Kernal Studio. Il transforme un source assembleur en programme, sans rien à installer.
lead: L’assembleur inclus dans Kernal Studio. Il transforme un source `.asm` en programme, sans rien à installer.
menu: { main: { weight: 30 } }
---

## Un premier programme {#first-program}

Celui-ci met en noir la bordure et le fond :

```asm
* = $0801 "BASIC stub"
        .word next      // adresse de la ligne BASIC suivante
        .word 10        // numéro de ligne
        .byte $9e       // SYS
        .text "2064"    // $0810 en décimal
        .byte 0         // fin de la ligne
next:   .word 0         // fin du programme BASIC

* = $0810 "Program"
start:  lda #0
        sta $d020       // bordure
        sta $d021       // fond
        rts
```

La première partie est un programme BASIC d’une ligne, `10 SYS 2064`. Il permet à `RUN` de lancer le code machine. Un nouveau projet assembleur le contient déjà.

## Ce qu’il accepte {#language}

- Toutes les instructions du 6510, opcodes illégaux compris.
- Constantes, étiquettes, données, et textes dans plusieurs encodages.
- Fichiers binaires et autres sources, importés à l’endroit voulu.
- Assemblage conditionnel avec `#if`. Le source peut savoir pour quelle machine il est compilé, et si elle est PAL ou NTSC.

Ce qui est écrit est ce qui se retrouve en mémoire, octet pour octet.

## Des erreurs claires {#errors}

Une erreur dit ce qui ne va pas et où, et elle est soulignée dans l’éditeur. Une valeur trop grande pour son instruction est signalée, jamais tronquée en silence. S’il reste une seule erreur, aucun programme n’est produit.

## Et Kick Assembler ? {#kick-assembler}

[Kick Assembler](https://www.theweb.dk/KickAssembler/) va beaucoup plus loin, et Kernal Studio fonctionne aussi avec lui :

| | KernalKompiler | Kick Assembler |
|---|---|---|
| Installation | inclus | Java et `KickAss.jar` |
| Instructions, étiquettes, données, imports | oui | oui |
| Conditions `#if` | oui | oui |
| Macros, boucles, fonctions, scripts | non | oui |

Chaque projet choisit le sien. Ce que KernalKompiler accepte est aussi valable pour Kick Assembler et donne les mêmes octets : un projet peut commencer avec le premier et passer au second sans être réécrit.

Le manuel complet du langage est dans l’application, avec la [documentation]({{< doc "documentation" >}}).
