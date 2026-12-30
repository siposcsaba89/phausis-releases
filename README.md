# Phausis RAW

Phausis RAW is a free raw developer for Windows, Linux and Android. You develop your photos on the graphics card and export them as JPEG or TIFF. It
never changes the raw file. It reads the raw files of Canon, Nikon, Sony, Fujifilm, Olympus/OM System, Panasonic, Leica and Pentax, and DNG. The program and its
manual are in English and Hungarian.

This is a **beta**: it can contain faults. Keep backups of your photos and edits.

This repository has the installers. The source code is in [siposcsaba89/phausis](https://github.com/siposcsaba89/phausis).

## Download

The [releases](https://github.com/siposcsaba89/phausis-releases/releases) have the installers, the newest first.

**Windows 10 and 11, 64 bit:** `Phausis-VERSION-setup.exe`. It needs no administrator rights.

**Windows 11 on ARM,** for computers with a Snapdragon processor: `Phausis-VERSION-arm64-setup.exe`. This is an experiment: automatic tests on an ARM
computer have passed, but nobody has tried it with the graphics of a Snapdragon yet. If you do, please open an issue and tell how it went.

The installers aren't signed yet, so Windows SmartScreen warns about an unknown program. Compare the SHA-256 first, as described below. Then choose "More info" and
"Run anyway".

**Linux, 64 bit:** `Phausis-VERSION-linux-x64.sh`, for Ubuntu 24.04 and distributions that are as new or newer (glibc 2.38, libstdc++ of GCC 14). Run it in a
terminal:

    sh Phausis-VERSION-linux-x64.sh

It installs for you alone, into `~/.local/opt/phausis`. `sh ~/.local/opt/phausis/uninstall.sh` removes it.

**Android 12 or newer, for tablets and phones:** `Phausis-VERSION-android.apk`. Tap the downloaded file, and allow your browser or file manager to install apps when
Android asks. It needs a graphics chip with Vulkan 1.1.

Windows and Linux need a graphics driver with Vulkan 1.2. To update, install the new file in the same way. Your edits and settings stay.

## Checking the download

Each file has another one with the same name and `.sha256`. The numbers have to be the same.

Windows, in PowerShell:

    Get-FileHash Phausis-VERSION-setup.exe

Linux, with both files in the same folder:

    sha256sum -c Phausis-VERSION-linux-x64.sh.sha256

This shows that the download is complete and is the file of this page.

## Licence

Phausis is open source under the Apache License 2.0: you may use it for everything, change it and pass it on. The whole text is in
[LICENCE.txt](LICENCE.txt), and [LICENCE.hu.txt](LICENCE.hu.txt) explains it in Hungarian. The name and the logo are not covered by it. The parts made by others keep their own licences, which are installed with the program.
Three source files come from LibRaw and are under the CDDL 1.0. Their source is in the folder `licences/libraw-source` of the installed program. In the
Android app, which is a ZIP file, it is in `assets/program/licences/libraw-source`.

## Reporting a problem

Open an [issue](https://github.com/siposcsaba89/phausis-releases/issues), in English or Hungarian. Write the version, your system and graphics card, what you
did, and what happened.

Without a GitHub account, write to phausis@outlook.com.

**Issues are public. Everybody can read them and download what you attach.** The program can make a problem report, a ZIP file on your desktop: the **?** button at the
top right, then "Problem report…". It leaves out your name, but it holds the names of your photo files, and crash files can hold small parts of the program's memory.
Look into it before you attach it. If you don't want to make it public, describe the problem without it. Attach a photo only if everybody may see it.
