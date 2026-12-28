---
title: Fonctionnalités
slug: fonctionnalites
description: Ce que fait Kernal Studio - projets, éditeur de code, compilation, débogueur, éditeurs de graphismes et de musique, Git et documentation.
lead: Ce que fait l’application, du projet vide à la disquette terminée. Les machines et ce qui s’y branche sont sur [la page de l’émulateur](/emulator/).
type: tour
aliases: [/ide/]
menu: { main: { weight: 10 } }
---

{{% feature shot="new-project" caption="Un nouveau projet" doc="projects" %}}
## Projets {#projects}

- **Un nouveau projet**, en assembleur ou en BASIC, commence par un petit programme prêt à tourner. N’importe quel dossier existant s’ouvre aussi.
- **Ses paramètres** le suivent : machine, assembleur, PAL ou NTSC, modèle de SID, lecteur de disquette.
- **Les fichiers** se créent, se renomment, se déplacent et se suppriment dans leur panneau. Un déplacement corrige les imports des sources assembleur.
- **Tout revient** au lancement suivant : onglets, vues découpées, curseurs, blocs repliés. Même les modifications non enregistrées, après un plantage.
{{% /feature %}}

{{% feature shot="hover-help" caption="L’aide d’une instruction" doc="editor" %}}
## Éditeur de code {#editor}

- **Des couleurs** pour l’assembleur, opcodes illégaux, 65C02 et DTV compris, et pour les BASIC V2, 7.0 et 3.5.
- **L’aide au survol** : ce que fait une instruction, ses indicateurs, ses modes, ses octets et ses cycles.
- **L’accès à la définition** d’une étiquette, d’une constante, d’une macro ou d’une ligne BASIC, et le retour.
- **Rechercher et remplacer** dans le fichier ou dans le projet, avec un aperçu.
- **Complétion** des instructions, des mots-clés BASIC et des noms de tout le projet.
- **Vue découpée**, repli du code, indentation automatique.
{{% /feature %}}

{{% feature shot="build-errors" caption="Un symbole inconnu, trouvé par l’assembleur" doc="building" %}}
## Compilation {#building}

- **F5** compile et exécute, F7 compile seulement. Les erreurs et les avertissements sont soulignés dans l’éditeur, avec le message sous la souris.
- **[KernalKompiler](/kernalkompiler/)**, l’assembleur, est inclus. Kick Assembler reste possible pour les projets qui demandent des macros, des boucles et des scripts, 64tass pour les sources en syntaxe Turbo Assembler, et ACME pour ceux dans la sienne ; les trois s’installent à part.
- **Le BASIC est vérifié** avant l’exécution : syntaxe, types, lignes manquantes, et pièges comme un mot-clé caché dans le nom d’une variable.
- **Disquette, cassette ou cartouche** : la compilation peut aussi créer le D64, le TAP ou, pour le C64, le CRT à distribuer.
{{% /feature %}}

{{% feature shot="debugger" caption="Source, écran, processeur, mémoire et surveillance" doc="debugger" %}}
## Débogueur {#debugger}

- **Pas à pas** détaillé, principal ou sortant, ou jusqu’au curseur, en assembleur. Ligne par ligne en BASIC.
- **Points d’arrêt** sur une ligne, une adresse ou une zone de mémoire, avec une condition et un nombre de passages à ignorer.
- **Mémoire** modifiable, avec les zones documentées du C64 en couleurs, et **surveillance** de valeurs, d’expressions et de variables BASIC.
- **Les puces** : voix du SID avec un oscilloscope, mémoire utilisée par le VIC-II, état du TED.
- **Le 1541 aussi** : le programme du lecteur de disquette a ses propres points d’arrêt et son pas à pas.
- **Le passé** : les 1 000 dernières instructions, et un retour en arrière jusqu’à 10 secondes.
{{% /feature %}}

{{% feature shot="bitmap" caption="L’éditeur de bitmaps" doc="graphics" %}}
## Sprites, fontes et images {#graphics}

- **Sprites** en haute résolution ou multicolores, avec un aperçu animé.
- **Fontes** de 1 à 256 caractères, dessinées à partir de rien ou des caractères du C64, avec l’aperçu d’un texte au choix.
- **Images** en haute résolution ou multicolores, avec ligne, rectangle, ellipse, remplissage, tramage, et un choix quand une cellule recevrait trop de couleurs.
- **Imports** depuis PNG, fichiers binaires, `.64c`, Art Studio, Doodle et Koala Painter.
- **Exports** en source assembleur et en données binaires, à chaque enregistrement si voulu.
{{% /feature %}}

{{% feature shot="music" caption="L’éditeur de musique" doc="music" %}}
## Musique {#music}

- **Un tracker à trois voix**, avec des notes jouées au clavier du PC et entendues à la saisie.
- **Des instruments** avec enveloppe, formes d’onde, largeur d’impulsion, vibrato, filtre et arpèges. Six sont prêts à l’emploi.
- **32 effets sonores** à jouer par-dessus la musique.
- **La même hauteur et le même tempo** sur les machines PAL et NTSC.
- **Un export avec son lecteur**, prêt à être appelé par le programme, ou en fichier `.sid`.
{{% /feature %}}

{{% feature shot="git-panel" caption="L’ancien texte d’une ligne, affiché depuis la marge" doc="git" %}}
## Git {#git}

- **Créer** un dépôt, créer des branches et en changer, choisir les fichiers, commiter et pousser.
- **Les modifications** se voient dans la marge, dans les onglets et dans la liste des fichiers. Un clic rétablit l’ancien texte.
{{% /feature %}}

{{% feature shot="documentation" caption="Une page du manuel du VIC-II" doc="documentation" %}}
## Documentation {#documentation}

- **Des manuels gratuits**, en français et en anglais : cette application, le BASIC, KernalKompiler, la mémoire et les puces du C64, le KERNAL, les périphériques et les formats de fichiers, le C128, le C16 et le Plus/4, le 6510 et ses cousins.
- **Dans des onglets**, à côté du code, avec sommaire, recherche et liens. F1 ouvre la page de l’instruction sous le curseur.
- **D’autres documents** peuvent être importés sous forme de paquets de documentation.
{{% /feature %}}

{{% feature shot="search" caption="Rechercher partout" doc="interface" %}}
## Interface {#interface}

- **Ctrl+Espace** cherche dans les commandes, le code et la documentation, depuis un seul champ.
- **Les panneaux** se placent à gauche, à droite, en bas, ou dans leur propre fenêtre. Deux dispositions, Édition et Débogage, suivent l’état du programme.
- **Sombre ou claire**, avec la couleur d’accent et les polices de son choix, et des thèmes d’éditeur à personnaliser.
- **En français ou en anglais**, selon le système ou au choix.
{{% /feature %}}

{{% feature %}}
## Ce qui manque {#limits}

- **Git** : pas de récupération (pull) ni de fusion.
- **Émulateur** : voir [ses limites](/emulator/#limits).
{{% /feature %}}
