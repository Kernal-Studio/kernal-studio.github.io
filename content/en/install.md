---
title: Install
description: Install Kernal Studio on Linux, Windows or macOS, give the ROMs of the machines, and run a first program.
lead: One file to download. An assembler is included; only the ROMs of the machines are missing.
menu: { main: { weight: 50 } }
---

<p><a class="btn btn-primary" href="{{< project >}}/releases/latest">Download the latest version</a></p>

<div class="systems">
<section>

### Linux

Make the `.AppImage` executable, then open it:

```bash
chmod +x kernal-studio-*.AppImage
```

Debian 12, Ubuntu 22.04, Fedora, RHEL 9 and later. Without FUSE, add `--appimage-extract-and-run`.

The first time, the AppImage offers to add itself to the applications menu, with its icon and its file types.

</section>
<section>

### Windows

Unpack the `.zip` and run `kernal-studio.exe`.

The program is not signed: at the warning, choose **More info**, then **Run anyway**.

</section>
<section>

### macOS

Open the `.dmg` and drag Kernal Studio to Applications.

The program is not signed: after a first attempt, choose **Open Anyway** in **System Settings ▸ Privacy & Security**.

</section>
</div>

The Windows and macOS packages have not been tried on real machines yet. [Reports are welcome]({{< project >}}/issues).

## First start {#first-start}

- **Give the ROMs** of the machine in **File ▸ Settings…**. They are copyrighted and not supplied. The C64 needs three: KERNAL, BASIC and characters. The 1541, the C128, the C16 and the Plus/4 have their own, needed only if you use them.
- **Create a project** from the welcome screen, in assembly or in BASIC.
- **Press F5** to build it and run it.
- **Download the manuals**, free, in **File ▸ Settings… ▸ Tools ▸ Documentation**.

{{< shot name="first-run" caption="Star Drift, the example of the manual, just built and started" >}}

Each step is detailed in [First steps]({{< doc "first-steps" >}}).

## Optional {#optional}

- **Kick Assembler** and Java, **64tass** or **ACME**, for the projects that use them.
- **Git**, for the Git panel.

## Updates {#updates}

**Help ▸ About Kernal Studio** looks for a newer version, installs it and restarts. The check at each start is off unless you ask for it.

## From the sources {#sources}

The code is on [GitHub]({{< project >}}), under the MIT licence. [CONTRIBUTING.md]({{< project >}}/blob/master/CONTRIBUTING.md) tells how to build it.
