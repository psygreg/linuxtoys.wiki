# TL;DR
The included resources in Optimized Defaults are:
- Shader Booster
- Preload
- Disabling split-lock mitigation
- CachyOS-ported SystemD configuration files
- Flatpak support if your system doesn't have it
- a fix for excessive Gnome *'<program> is not responding'* prompts

Optionally, you may install the *linux-cachyos* kernel (Arch/Fedora and derivatives) or *linux-psycachy* kernel (Debian/Ubuntu and derivatives).

## [Shader Booster](https://github.com/psygreg/shader-booster)
A patch of my own authorship, that **increases the maximum shader cache size globally, for any GPU** - even integrated graphics! It will increase its maximum size from 2GB to 12GB, with patches provided for Nvidia (`modeset` and `nvidia-open`) and `mesa`-driven GPUs. Differently than other 'solutions' found on the internet, this does not disable cleanup, avoiding indefinite accumulation of shader caches. 

## Preload
Simple daemon that preloads libraries commonly used by the apps you use the most for increased system responsiveness. Silently runs in the background and doesn't require any user interaction, ever.

## Split-lock mitigation disabler
While split-lock mitigation was added to the kernel with good intent - to enforce better practices for developers - they will cause performance issues on some older apps and games, specially the ones made by Playstation Studios. As that mitigation isn't for security purposes, it is safe to disable.

## CachyOS-ported SystemD configuration files
CachyOS uses many custom-made Systemd configuration files for a variety of reasons, ranging from fixing weird audio issues to improving performance on Nvidia GPUs. The ones that are added to your system were tested and filtered by myself and the community of LinuxToys users, and are bug-free regardless of where you use them.

## Flatpak support
Adds support for installing and running flatpaks on your system, if it doesn't already have that onboard. It will also install `gnome-software` with the necessary plugin to install flatpaks from GUI if you're on Ubuntu. 

## Fix - *'<program> is not responding'* prompts on Gnome
They are very annoying and lead to a lot of confusion, making people sometimes believe their computer has an issue when it doesn't - it's just Gnome's tolerance for unresponsiveness on apps being excessively tight. Giving apps 20 seconds to load instead of just the 5 they have by default makes the problematic behaviour disappear, while keeping the desired prompt in case an app *actually* crashes.