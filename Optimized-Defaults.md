# TL;DR
The included resources in Optimized Defaults are:
- [Shader Booster](https://github.com/psygreg/shader-booster)
- EarlyOOM
- Disabling split-lock mitigation
- CachyOS-ported SystemD configuration files
- Flatpak support if your system doesn't have it
- a fix for excessive Gnome *'<program> is not responding'* prompts

Exclusively for Laptop mode:
- [autoCPUfreq](https://github.com/AdnanHodzic/auto-cpufreq)
- TLP
- Ethtool (with tweaks) 

Optionally, you may install the *linux-cachyos* kernel (Arch/Fedora and derivatives) or *linux-psycachy* kernel (Debian/Ubuntu and derivatives).

# Both modes

## Shader Booster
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

# Laptop-only

## autoCPUfreq
Automatic CPU speed & power optimizer for Linux. Actively monitors laptop battery state, CPU usage, CPU temperature, and system load, ultimately allowing you to improve battery life without making any compromises. It will only trigger lower power modes while on battery.

## TLP
A daemon that allows for better power management on hard drives. On desktops, their power draw doesn't make much of a difference; however, on laptops that use very low power, being able to suspend hard drives not in use can significantly increase the system's efficience. It comes with TLPUI for those who want to tinker with it beyond default settings.

## Ethtool (and tweaks)
`ethtool` itself is a tool to manage networking on Linux, but here it serves a specific purpose: disabling the ethernet port if it's not in use. Small power savings on laptops add up, and we're going for all of them here. 

# LinuxToys Atom-only

## Automatic system updates
Enables the automatic update feature with rpm-ostree. It's set to `stage` mode, which means it will silently download the updates and create a new deployment, which will be applied at the next boot. No need to worry about not rebooting for a while as well: the new deployment-in-waiting will be updated without issue if you still didn't reboot.

## Kernel module signing for Secure Boot
Set up using [silverblue-akmods-keys](https://github.com/CheariX/silverblue-akmods-keys) by CheariX. It will automatically sign kernel modules after installed: Nvidia drivers, VirtualBox, and all in between.