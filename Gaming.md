# TL;DR

The Gaming menu options install packages as displayed by themselves, some with tweaks which are elaborated upon in this page. Flatpaks will be preferred for consistency - specially on Debian/Ubuntu-based systems - when viable and unproblematic. This menu is a **checklist**, so you can mark and install multiple options at once.

# Apps and features you may not know

## Lutris
A game preservation platform and game launcher capable of running both Windows games through WINE and Proton and a lot - and I really mean a LOT - of emulators. The swiss army knife of gaming on Linux.

## Heroic Games Launcher
A launcher made to manage games from **Epic Games Store**, **GOG Galaxy** and **Amazon Games** by using those services' APIs to get your library and download and install games. It is the best approach to running games from them.

## ProtonPlus
A flatpak app for easy management of runners across all different launchers you may have. It's very simple and intuitive to use, and always has everything you need a few clicks away.

## SteamTinkerLaunch
An add-on to Steam that allows running mods that are not obtained through Steam Workshop, among other tweaks. You must select it as the game's runner - instead of e.g. Proton - to use it.

## NexusMods
Another mod loader for Linux. Currently has very limited support for games, but that should improve soon!

## Sober
A flatpak app that allows you to play Roblox. It does so by running the Android version of the game, and its code is proprietary in order to comply with Roblox Corporation's demands to not allow it to facilitate cheaters into the game in any capacity.

## Bedrock Launcher
Allows you to play Minecraft: Bedrock Edition a.k.a. Minecraft for Windows on Linux. Some people enjoy it better than Java Edition, so there you have it. Requires you to have the Android app purchased on your Google account's Play Store.

## Lossless Scaling on Linux - [LSFG-VK](https://github.com/PancakeTAS/lsfg-vk)
Installs a compatibility layer for the famous Lossless Scaling on Linux. It still requires you to have Lossless Scaling for Windows to work, and I recommend checking their wiki for configuration and usage instructions.

## Gamemode
A library containing a series of enhancements and tweaks for gaming using process priorities and kernel performance scheduler triggers. It comes by default on Fedora, and is not compatible with `ananicy-cpp` used in CachyOS - so you should avoid installing it if you're using that operating system.

## Gamescope
Valve's microcompositor that, among other things, allows you to upscale games using FSR. Ideally used through Lutris or Heroic for an easy time setting it up, this installer also includes all necessary flatpak runtimes.

## Mangohud, GOverlay and Mangojuice
Allows you to watch realtime statistics of your system's CPU, CPU and memory usage and temperature like RivaTuner/Afterburner on Windows. While Mangohud provides the HUD itself, GOverlay and Mangojuice are used to set it up to your liking, which one of those you will use is down to personal preference. This installer also includes all necessary flatpak runtimes.

## [Shader Booster](https://github.com/psygreg/shader-booster)
A patch of my own authorship, that **increases the maximum shader cache size globally**, for any GPU - even integrated graphics! It will increase its maximum size from 2GB to 12GB, with patches provided for Nvidia (`modeset` and `nvidia-open`) and `mesa`-driven GPUs. Differently than other 'solutions' found on the internet, this does not disable cleanup, avoiding indefinite accumulation of shader caches. Also installed by Optimized Defaults.

## Disable SLM - Split-lock mitigation disabler
While split-lock mitigation was added to the kernel with good intent - to enforce better practices for developers - they will cause performance issues on some older apps and games, specially the ones made by Playstation Studios. As that mitigation isn't for security purposes, it is safe to disable.

## [Oversteer](https://github.com/berarma/oversteer)
An app for setting up steering wheels for gaming on Linux. I recommend taking a loot at their repository linked above to check if your device is compatible with it. The necessary udev rules for it to work are set up with the app when you choose its option.

## [WiVRn](https://github.com/WiVRn/WiVRn)
WiVRn wirelessly connects a standalone VR headset to a Linux computer. You can then play PCVR games on the headset while processing is done on the computer. It supports a wide range of headsets such as Quest 1 / 2 / Pro / 3 / 3S, Pico Neo 4, HTC Vive Focus 3, HTC Vive XR elite and most other Android based headsets.

## Custom WINE runners

They will not be talked about in any detail here because the developers of games which are covered by them are knowingly hostile to Linux userbase, and mentioning them openly could result in developers chasing after users. 