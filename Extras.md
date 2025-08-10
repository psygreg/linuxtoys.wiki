# TL;DR
Here you can find the performance tweaks that are also part of the Optimized Defaults, individually, alongside some more experimental stuff. It also has installers for Nvidia drivers on Fedora, OpenSUSE and derivatives of those and up to date driver installation for Debian. The firewall setup is not necessary in Fedora and Linux Mint, and the swapfile - while it works - it isn't recommended on Fedora and CachyOS. If installing the kernel with CachyOS patches on Debian/Ubuntu, you may need to use the LTS variant of `linux-psycachy` if running a Nvidia GPU for its driver module to attach properly.

# Features
## Firewall Setup
Sets up a firewall with ideal defaults using `ufw`, installing it if it's not offered and enabling it if it was shipped with your system but disabled by default. The defaults set are to **Allow outgoing** (as you probably want to connect to the internet) and **Ignore incoming** - so you will receive only responses to your requests, and incoming connections will be timed out instead of denied, tricking scrapers and other crawlers into writing off your connection as inactive. This is not necessary in Linux Mint, which has a firewall with the same defaults already enabled, and Fedora, which has its own, more complex firewall solution enabled and properly set up by default.

## Swapfile
Creates a 8GB file that takes the role that would usually be taken by a swap partition, allowing for more flexibility on where to place it and to removing it later if needed. It's not recommended to use on Fedora and CachyOS, both of which use `zram` instead of traditional swapping by default and work better with that approach.

## Flatpak Enabler
Installs `flatpak` on your system, allowing you to use apps from Flathub and other repositories for that type of packaging. It is required and will be installed for many other apps offered in LinuxToys, so if you installed other apps chances are this was already done for you after a quick prompt. If it wasn't, still, there's an option for you to do it here. It will also install `gnome-software` and necessary plugins if you're using Ubuntu for a GUI to install and manage your flatpaks.

## [LucidGlyph](https://github.com/maximilionus/lucidglyph)
A set of freetype tweaks to improve readability of small text, specially for people with impaired eyesight in any capacity. While ClearType-esque settings can be achieved by full hinting and RGB subpixels on Plasma and Gnome desktops, those settings are not available in other desktops, making that setup much trickier. LucidGlyph steps in to solve that, while taking a more radical approach replacing subpixels by full pixels. Because of that, it's not recommended to use if you work with design in any capacity, as it will not display fonts accurately for printing.

## Preload
An old yet useful, simple daemon that runs constantly in the background and, after some time to understand patterns of usage, loads the most used libraries for your apps to memory before you even open them, making the system more responsive - although at the expense of some RAM.

## [PhotoGIMP](https://github.com/Diolinux/PhotoGIMP)
A patch for optimizing GIMP 3.0+ for Adobe Photoshop users, which changes GIMPs UI to mimic most of Photoshop's behaviour. It requires having GIMP installed from Flathub.

## [GRUB-btrfs](https://github.com/Antynea/grub-btrfs)
Improving the grub bootloader by adding a btrfs snapshots sub-menu, allowing the user to boot into snapshots, GRUB-btrfs supports manual snapshots as well as snapper, timeshift, and yabsnap created snapshots. It cannot be used in systems that are not running GRUB as their bootloader, don't have systemd as their init, or use a custom implementation of GRUB (`rpm-ostree`-based systems, for example; that's why this option is not available on LinuxToys Atom).

## Power Optimizations
Configures all optimizers also present in the [Optimized Defaults for Laptops](https://github.com/psygreg/linuxtoys/wiki/Optimized-Defaults#laptop-only).

## Touchégg
A GUI for controlling multi-touch gestures on touchpads. This only works on X11, as Wayland supports such gestures by defaults.

## iNet Wireless Daemon
An improved daemon for wireless networking made by Intel with better latency and speed compared to the traditional `wpa-supplicant`. It's not included in the Optimized Defaults for now because it can cause problems with some enterprise networks, but it's recommended to use for domestic users.

## linux-cachyos Kernel Installer
Installs `linux-cachyos` for Fedora and Arch-based systems, or `linux-psycachy` for Debian/Ubuntu-based systems. Alternatively, for Debian/Ubuntu, can open my kernel compiler script for a custom build - but unless you really know what you're doing, you should stick with the prebuilt packages offered in quick install. You may need to use the LTS variant of `linux-psycachy` if running a Nvidia GPU for its driver module to attach properly.

## Media Codecs for OpenSUSE and Fedora
Installs `libavcodec-freeworld` on Fedora, or `opi` and the `codecs` metapackage from it on OpenSUSE. Fixes issues with videos not playing back in most web pages after a default installation of those operating systems.

## SELinux fix for OpenSUSE
Changes one of the system's SELinux policies to allow WINE/Proton to work on it.

## Nvidia Driver installer
Installs Nvidia drivers for Debian, Fedora-based and OpenSUSE-based operating systems. Three options are provided: the `open-kernel` current version for RTX GPUs, the traditional closed-source current version for GTX GPUs that are still supported, and version 470 drivers for Maxwell, Kepler and Fermi GPUs (GeForce 6xx, 7xx, 8xx, as well as MXxxx for laptops).

## [Chaotic AUR](https://aur.chaotic.cx/)
Enables this repository, for Arch-based systems only. It is a curated collection of prebuilt binaries from the Arch User Repository packages.

## Debian Fixer
Adds `non-free` and `contrib` repository options to Debian, starting with Trixie. Also adds the current user to sudoers if they are not already there.

## LSW - Linux Subsystem for Windows
While its name is a joke with WSL, Windows Subsystem for Linux, it's fundamentally a Windows hypervisor running on a docker (LinuxToys) or podman (LinuxToys Atom) container, with simplified controls displayed as icons in your app menu, so you will be able to use it even having no knowledge of docker container management. User prompts are kept at a minimum by getting RAM and CPU availability to the hypervisor by automatically calculating a share from the available resources - half the CPU threads, and a third of the RAM up to 16GB. For LinuxToys Atom and Fedora-based systems, you can't set a custom directory for the container due to SELinux policies.  

# LinuxToys Atom-only

## Automatic system updates
Enables the automatic update feature with rpm-ostree. It's set to `stage` mode, which means it will silently download the updates and create a new deployment, which will be applied at the next boot. No need to worry about not rebooting for a while as well: the new deployment-in-waiting will be updated without issue if you still didn't reboot. Included in the Optimized Defaults for Atom.

## Kernel module signing for Secure Boot
Set up using [silverblue-akmods-keys](https://github.com/CheariX/silverblue-akmods-keys) by CheariX. It will automatically sign kernel modules after installed: Nvidia drivers, VirtualBox, and all in between. Included in the Optimized Defaults for Atom.
  