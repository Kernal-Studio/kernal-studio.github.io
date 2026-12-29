---
title: Installation
slug: installation
description: Installer Kernal Studio sur Linux, Windows ou macOS, indiquer les ROM des machines et lancer un premier programme.
lead: Un seul fichier à télécharger. Un assembleur est inclus ; seules les ROM des machines manquent.
menu: { main: { weight: 50 } }
---

<p><a class="btn btn-primary" href="{{< project >}}/releases/latest">Télécharger la dernière version</a></p>

<div class="systems">
<section>

### Linux

Rendre le fichier `.AppImage` exécutable, puis l’ouvrir :

```bash
chmod +x kernal-studio-*.AppImage
```

Debian 12, Ubuntu 22.04, Fedora, RHEL 9 et suivants. Sans FUSE, ajouter `--appimage-extract-and-run`.

La première fois, l’AppImage propose de s’ajouter au menu des applications, avec son icône et ses types de fichiers.

</section>
<section>

### Windows

Décompresser le `.zip` et lancer `kernal-studio.exe`.

Le programme n’est pas signé : à l’avertissement, choisir **Informations complémentaires**, puis **Exécuter quand même**.

</section>
<section>

### macOS

Ouvrir le `.dmg` et glisser Kernal Studio dans Applications.

Le programme n’est pas signé : après une première tentative, choisir **Ouvrir quand même** dans **Réglages Système ▸ Confidentialité et sécurité**.

</section>
</div>

Les paquets pour Windows et macOS n’ont pas encore été essayés sur de vraies machines. [Les retours sont bienvenus]({{< project >}}/issues).

## Premier lancement {#first-start}

- **Indiquer les ROM** de la machine dans **Fichier ▸ Paramètres…**. Elles sont protégées et ne sont pas fournies. Le C64 en demande trois : KERNAL, BASIC et caractères. Le 1541, le C128, le C16 et le Plus/4 ont les leurs, utiles seulement à qui s’en sert.
- **Créer un projet** depuis l’écran d’accueil, en assembleur ou en BASIC.
- **Appuyer sur F5** pour le compiler et l’exécuter.
- **Télécharger les manuels**, gratuits, dans **Fichier ▸ Paramètres… ▸ Outils ▸ Documentation**.

{{< shot name="first-run" caption="Star Drift, l’exemple du manuel, tout juste compilé et lancé" >}}

Chaque étape est détaillée dans [Premiers pas]({{< doc "first-steps" >}}).

## Facultatif {#optional}

- **Kick Assembler** et Java, **64tass** ou **ACME**, pour les projets qui les utilisent.
- **Git**, pour le panneau Git.

## Mises à jour {#updates}

**Aide ▸ À propos de Kernal Studio** cherche une version plus récente, l’installe et redémarre. La vérification à chaque lancement est désactivée par défaut.

## À partir des sources {#sources}

Le code est sur [GitHub]({{< project >}}), sous licence MIT. [CONTRIBUTING.md]({{< project >}}/blob/master/CONTRIBUTING.md) explique comment le compiler.
