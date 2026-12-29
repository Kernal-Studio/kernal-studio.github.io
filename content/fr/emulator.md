---
title: Émulateur
slug: emulateur
description: Les machines émulées par Kernal Studio, leurs lecteurs, cassettes, cartouches et manettes, les instantanés et l’enregistrement, et les limites.
lead: Quatre machines pour essayer ses programmes, avec ce qui s’y branche.
type: tour
menu: { main: { weight: 20 } }
---

{{% feature shot="plus4" caption="Un programme BASIC sur un Plus/4" doc="emulator" %}}
## Machines {#machines}

- **Commodore 64**, PAL et NTSC, au cycle près : effets raster, bordures ouvertes, astuces de sprites.
- **Commodore 128** : 128 Ko, BASIC 7.0, mode rapide, écrans de 40 et 80 colonnes, mode C64.
- **Commodore 16** : BASIC 3.5, avec 16, 32 ou 64 Ko.
- **Plus/4** : BASIC 3.5, 64 Ko, programmes intégrés.

Le SID est un 6581 ou un 8580, le VIC-II celui des premiers C64 ou du C64C. Le mode accéléré va aussi vite que l’ordinateur le permet.

L’écran peut occuper tout le moniteur, avec un **effet CRT** au besoin : lignes de balayage, courbure et bavure des couleurs, le tout réglable.
{{% /feature %}}

{{% feature shot="drive-menu" caption="Les commandes du lecteur de disquette" doc="media" %}}
## Disquettes, cassettes et cartouches {#media}

- **Lecteur 1541** qui se comporte comme le vrai, chargeurs rapides compris, et 1551 pour le C16 et le Plus/4. Disquettes en D64 et G64.
- **Magnétophone** avec toutes ses touches et son compteur. Cassettes en TAP et T64, enregistrement compris.
- **Cartouches** CRT, pour le C64 et le C128 : standard, Simons’ BASIC, Ocean, Epyx FastLoad, Magic Desk, EasyFlash.
- **Cartouches freezer**, avec leurs boutons de gel et de réinitialisation : Action Replay, Retro Replay, Nordic Power, Atomic Power, Final Cartridge I et III, KCS Power, Super Snapshot V5, Freeze Frame.

Ce qu’un programme écrit n’est gardé dans un fichier que s’il est enregistré.
{{% /feature %}}

{{% feature shot="joystick" caption="Le panneau Manette" doc="emulator#joysticks" %}}
## Clavier et manettes {#controllers}

- **Clavier du PC**, par caractère ou par position comme sur la vraie machine, et clavier à l’écran avec les symboles graphiques.
- **Manettes** sur les deux ports, avec le clavier, une manette de jeu ou celle de l’écran, et le tir automatique.
- **Souris 1351, paddles et crayon optique** sur le C64 et le C128, avec la souris du PC.

Chaque projet se souvient de ce qui est branché.
{{% /feature %}}

{{% feature shot="snapshots" caption="Les instantanés d’un projet" doc="snapshots" %}}
## Instantanés et enregistrement {#snapshots}

- **Retour en arrière** jusqu’à 10 secondes, en maintenant une touche.
- **Dix emplacements rapides**, et des instantanés nommés, gardés avec leur image.
- **Instantanés de VICE** (`.vsf`) du C64, en lecture et en écriture.
- **Captures d’écran** en PNG, et **vidéo** avec le son en MP4, ou en GIF animé.
{{% /feature %}}

{{% feature %}}
## À quoi il sert {#purpose}

Cet émulateur sert à tester les programmes en cours d’écriture. Il a été entièrement généré par IA. Tous ses réglages ont été faits en comparant ses résultats à ceux de [VICE](https://vice-emu.sourceforge.io/), l’émulateur de référence des machines Commodore : instructions, images et son.

**Pour jouer ou pour émuler un Commodore, utiliser VICE**, et soutenir son équipe, qui a fait un travail incroyable, à la main.

Un programme qui fonctionne dans VICE et pas ici est un bug : [le signaler]({{< project >}}/issues), sans joindre de ROM ni de programme protégé.
{{% /feature %}}

{{% feature %}}
## Limites {#limits}

- **ROM des machines** : non fournies, pour des raisons légales. Leur emplacement s’indique dans les paramètres.
- **C16 et Plus/4** : les effets qui changent l’affichage au milieu d’une ligne ne sont pas montrés.
- **C128** : ni CP/M, ni lecteur 1571.
- **Lecteur de disquette** : un seul, le numéro 8.
- **Cartouches** : quelques freezers ne sont pas pris en charge (Super Snapshot V4, Final Cartridge Plus, Expert, Magic Formel).
{{% /feature %}}
