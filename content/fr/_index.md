---
title: Kernal Studio
description: Application de bureau pour créer des programmes pour Commodore 64, Commodore 128, Commodore 16 et Plus/4. Code, graphismes, musique, émulateur et débogueur dans une seule fenêtre.
hero:
  kicker: Commodore 64 · Commodore 128 · Commodore 16 · Plus/4
  title: Créer un programme Commodore, <em>de la première ligne à la disquette</em>
  lead: Écrire en assembleur ou en BASIC, dessiner les graphismes, composer la musique, puis exécuter et déboguer le résultat. Le tout dans une seule application, sans rien d’autre à installer pour compiler un programme.
  note: Libre et gratuit. Linux, Windows et macOS. En français et en anglais.
  shot: main-window
  caption: Les fichiers à gauche, le source au milieu, l’écran du C64 et son processeur à droite
cards:
  title: Tout dans une seule fenêtre
  items:
    - { title: Écrire, page: /features, anchor: editor, text: "Assembleur et BASIC en couleurs, repli du code, accès aux définitions, recherche dans tout le projet, aide au survol." }
    - { title: Compiler, page: /features, anchor: building, text: "Une touche compile et exécute. L’assembleur est inclus, et le BASIC est vérifié avant l’exécution." }
    - { title: Exécuter, page: /emulator, text: "Quatre machines, avec lecteur de disquette, magnétophone, cartouches, manettes, souris et paddles." }
    - { title: Déboguer, page: /features, anchor: debugger, text: "Points d’arrêt, pas à pas, surveillance et mémoire, en assembleur comme en BASIC. Et une touche pour revenir en arrière." }
    - { title: Dessiner, page: /features, anchor: graphics, text: "Des éditeurs de sprites, de fontes et d’images, qui écrivent le source à importer." }
    - { title: Composer, page: /features, anchor: music, text: "Un tracker SID à trois voix, avec son lecteur et des effets sonores pour le programme." }
    - { title: Distribuer, page: /features, anchor: building, text: "La compilation peut aussi créer une disquette, une cassette, et une cartouche pour le C64." }
    - { title: Garder l’historique, page: /features, anchor: git, text: "Commiter, pousser, changer de branche et voir les modifications sans quitter le code." }
    - { title: Se documenter, page: /features, anchor: documentation, text: "Les manuels des machines et de leurs puces à côté du code. F1 ouvre la bonne page." }
highlights:
  - title: Voir ce que fait la machine
    text: |
      Le programme s’arrête à l’endroit voulu, et tout se lit : registres, mémoire, pile, sprites utilisés, chaque voix du SID.

      Arrêt trop tardif ? Maintenir **Ctrl+Maj+Retour arrière** pour remonter jusqu’à 10 secondes.
    shot: debugger
    caption: Arrêt sur un point d’arrêt
    page: /features
    anchor: debugger
    link: Le débogueur
  - title: Dessins et musique font partie du projet
    text: |
      Sprites, fontes, images et morceaux s’ouvrent dans des onglets, comme tout autre fichier. À chaque enregistrement, ils peuvent écrire le source assembleur et les données que le programme importe.
    shot: sprites
    caption: L’éditeur de sprites
    page: /features
    anchor: graphics
    link: Les éditeurs
machines:
  title: Quatre machines
  items:
    - { name: Commodore 64, text: "PAL et NTSC, au cycle près : effets raster, bordures ouvertes, astuces de sprites." }
    - { name: Commodore 128, text: "128 Ko, BASIC 7.0, mode rapide, écrans de 40 et 80 colonnes, mode C64." }
    - { name: Commodore 16, text: "BASIC 3.5, avec 16, 32 ou 64 Ko." }
    - { name: Plus/4, text: "BASIC 3.5, 64 Ko, et ses programmes intégrés." }
notice:
  title: Pour jouer, préférer VICE
  text: |
    L’émulateur de Kernal Studio sert à tester les programmes en cours d’écriture. Il a été entièrement généré par IA, puis ajusté en comparant ses résultats à ceux de [VICE](https://vice-emu.sourceforge.io/), l’émulateur de référence des machines Commodore.

    Pour jouer ou pour émuler un Commodore, utiliser VICE, et soutenir son équipe : sans son travail, fait à la main, cet émulateur ne serait pas ce qu’il est.
---
