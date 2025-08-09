# TL;DR
These apps will be installed as flatpaks when feasible to do so. Some of them are only distributed in that type of packaging. **Waydroid will not work properly with Nvidia graphics cards** - you may use your integrated graphics from the CPU if you have that - and will not be installed on OpenSUSE, which requires additional setup that is impossible to automate.

# Apps you may not know
## GPU Screen Recorder
A high-performance screen recording tool that uses GPU acceleration (via NVENC, VA-API, etc.) to capture gameplay or desktop activity with minimal performance loss. Included in Psygreg's Selection.

## Mission Center
A modern system monitor for Linux, providing real-time CPU, GPU, memory, disk, and network usage with a sleek interface inspired by Windows Task Manager. Included in Psygreg's Selection.

## HandBrake
An open-source video transcoder that converts videos from nearly any format to widely supported codecs like H.264, H.265, or AV1, with extensive compression and quality settings.

## Solaar 
A Linux device manager for Logitech’s Unifying Receiver and other Logitech peripherals, enabling pairing, battery monitoring, and device configuration.

## OpenRazer
A Linux driver and user-space tools suite for Razer peripherals, allowing control over RGB lighting, DPI, battery status, and device-specific features. It should take precedence over OpenRGB for such devices.

## OpenRGB
A vendor-independent RGB lighting control application that manages LEDs on various PC components and peripherals without manufacturer software.

## StreamController
A tool for configuring and controlling Stream Decks and similar macro keypads, enabling custom buttons, icons, and automation for streaming or productivity.

## Flatseal
A permissions manager for Flatpak applications, allowing users to review and modify sandboxed app permissions through a graphical interface. Included in Psygreg's Selection.

## Warehouse
A graphical manager for Flatpak apps and runtimes, helping install, update, remove, and clean up unused packages, and allowing to store snapshots of desired flatpaks just in case.

## Easy Effects
An advanced audio processing application for PipeWire, offering real-time effects, equalizers, and filters for system-wide or application-specific sound.

## QPWGraph
A patchbay tool for PipeWire that lets you visually connect audio and MIDI nodes, similar to QjackCtl but for PipeWire.

## btrfs-Assistant
A GUI utility for managing Btrfs filesystems, providing snapshot creation/restoration, subvolume management, and balance operations.

## LACT
The Linux AMD Control Tool, used for monitoring and adjusting settings on AMD GPUs, such as clock speeds, voltages, and power limits.

## Waydroid
A container-based Android environment for Linux, enabling Android apps to run natively alongside Linux applications. This feature is blocked for OpenSUSE, and for that group of operating systems it requires additional setup that is impossible to automate properly. It will also not work properly with Nvidia graphics, as Android doesn't have drivers for their GPUs - you may use your integrated graphics from the CPU if you have that.

## Rusticl
An OpenCL implementation written in Rust and integrated into Mesa, allowing GPUs to run OpenCL workloads across supported hardware. LinuxToys patches your current mesa drivers to work with Rusticl for better performance.