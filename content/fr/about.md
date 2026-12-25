---
title: À propos
slug: a-propos
description: Pourquoi Kernal Studio existe, comment il a été fait, d’où vient son nom, et comment aider.
lead: Un outil personnel, publié au cas où il serait utile à d’autres.
menu: { main: { weight: 60 } }
---

## Pourquoi {#why}

Programmer un Commodore demande d’habitude plusieurs outils séparés : un éditeur de texte, un assembleur, un émulateur, un programme pour dessiner les sprites, un autre pour la musique. Kernal Studio existe parce que son auteur voulait tout le cycle dans une seule fenêtre : écrire, compiler, exécuter, comprendre, recommencer.

## Pour qui {#who}

Pour qui écrit des programmes pour C64, C128, C16 ou Plus/4 et préfère rester dans une seule application. Et pour qui apprend : un assembleur, le BASIC, des manuels et un exemple sont à portée de main, et un débogueur montre ce que fait chaque instruction.

## Comment l’émulateur a été fait {#emulator}

Il a été entièrement généré par IA, puis ajusté en comparant ses résultats à ceux de [VICE](https://vice-emu.sourceforge.io/). Il sert à tester des programmes, pas à remplacer VICE. [En savoir plus sur l’émulateur](/emulator/#purpose).

## Le nom {#name}

Le KERNAL est le système contenu dans la ROM des machines Commodore. Son orthographe est une faute qui est restée.

## Participer {#contribute}

- **Un bug, ou un manque** : [ouvrir un ticket]({{< project >}}/issues), avec le système, la version et les étapes qui y mènent. Ne jamais joindre de ROM ni de programme protégé.
- **Une erreur dans un manuel** : les sources des manuels sont aussi [sur GitHub]({{< repo >}}).
- **Un Mac ou un PC sous Windows** : les paquets pour ces systèmes n’ont jamais été essayés sur de vraies machines.

Kernal Studio est sous licence MIT.
