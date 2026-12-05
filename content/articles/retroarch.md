---
title: "RetroArch is a Perfect Example of the Worst UI Design"
date: 2026-10-04T14:20:02-05:00
draft: true
---

[RetroArch](https://www.retroarch.com/index.php) is the official font-end for libretro, it runs on just about everything
and has all the features libretro can provide. It's the usual choice when trying to run old games on a random piece of
hardware. Its setup and continuous use, even by Linux gaming standards, are involved and annoying. And the
particular alignment of technical debt, negligence, and fragmentation that caused it illustrates problems with how
software design is done in Linux.

I have dealt with RetroArch intermittently for 4 or 5 years, navigating its flaws and debugging its errors
partially taught me how Linux worked. And as a challenge, I went through the process of setting up RetroArch on a modern x86
desktop Linux distro[^1]. Noting everything that is egregiously bad, contemplating how it could be fixed, and why it is
currently in that state.

## Installation

The Official Linux "Installation Instructions" page notes:

> These instructions will install RetroArch. Cores should be downloaded from within the program using the Online Updater's Core Updater, if possible. Some distros patch out the Online Updater, in which case you'll need to install cores using your package manager.

But doesn't give any of the supplemental packages required to make these versions of RetroArch useful. For example, the installation command for Arch Linux is listed as:

`sudo pacman -Sy retroarch`

When it _should really_ be:

`sudo pacman -Sy retroarch retroarch-assets-ozone libretro-...`

If your package manager doesn't have all the cores you want, which is usually the case, you will have to download them from https://buildbot.libretro.com/assets/cores/
into `.config/retroarch/cores/`, which no documentation specifies.

## The Settings Menu

After installing RetroArch and its required assets, which is annoying enough, making RetroArch fun to use
requires going through most of the settings menu. The combination of no sensible defaults and an extremely
large amount of options means that you can spend more time making sure things work, or trying to figure out
why they don't, than actually playing games.

And even after providing options for UI, Video, Audio, Input, Latencty, Frame Throttle, Drivers,
Playlists, Cores, Saving, Recording, Configuration, Accessibility, Power Management, Network, Users,
Directories, and Logging, it still manages to not be enough. Leaving large gaps that make both Desktop
and Kiosk use less capable. And the solutions for these in both cases are often hacked together and
barely functional.

RetroArch is the only emulator that required me to manually set the bindings for a standard controller.
In every other case, the program could automatically provided a functional controller mapping, with the
option to change it. And the fact you can't plug a controller in without configuring it makes using RetroArch
in an environment without a keyboard much more annoying.

The file browser in RetroArch begins at root unless changed in the settings menu

The RetroArch UI was designed to minimize code, simplifying the entire UI into a large tree, This is fine

The RetroArch keyboard

##

The sheer scope of what RetroArch seeks to provide, and to so much hardware, causes the number of
supported contexts to grow exponentially with each feature added and environment supported. For almost
all C programs, this creates an extremely large amount of bugs while simultaneously making replication and forking
harder. The "Microsoft Office/Perl Problem" of anyone only using 20% of an applications features, but everyone
using a different 20%, means that most alternatives will

[^1]: Arch, by the way.
