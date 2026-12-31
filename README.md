# ActiveLauncher

LiveNetwork's desktop launcher for the Korean **Hwalseong Special City (활성특별시)** community on Minecraft Java Edition. This repository contains the project website and screenshots for version 2.1.0. The launcher source code, credentials and game files are not included here.

![ActiveLauncher home screen with the Hwalseong skyline](launcher.png)

## Player experience

1. Players sign in through Microsoft in their default browser. The launcher checks Minecraft access and the Java profile.
2. The launcher prepares a separate Minecraft 26.3 installation with Fabric Loader and Fabric API. Players can review optional mods before starting.
3. Quick Play opens the community server. Players can also disable optional mods or restore a previous file from a local backup.

The launcher targets 64-bit Windows and macOS on Apple Silicon and Intel. The interface is in Korean.

## Mod discovery

![Mod search in the Korean interface](mods.png)

Modrinth supports in-app search. The current CurseForge workflow opens the official site and lets a player import a downloaded Fabric JAR. The planned integration would let players browse compatible releases, review required dependencies, and install eligible files in the launcher.

The design respects third-party distribution preferences. If a project requires a manual download, the player visits the original project page. LiveNetwork does not operate a mirror of mod files. The CurseForge API integration is under development. No platform approval is claimed.

## About this project

ActiveLauncher is an independent community project. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft. Third-party names and artwork belong to their respective owners.
