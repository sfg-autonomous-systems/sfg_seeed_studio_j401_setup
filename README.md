# SFG Seeed Studio J401 Setup

> [!warning]
> The provided setup scripts only work with JetPack version 7.2 (Jetson Linux R39.2, Ubuntu 24.04) flashed with Seeed Studio's image!
> For JetPack 6.1, use the [`jetpack-6.1`](https://github.com/sfg-autonomous-systems/sfg_seeed_studio_j401_setup/tree/jetpack-6.1) tag of this repository.

> [!caution]
> Never switch an Orin NX on the J401 to the `MAXN_SUPER` power mode (`nvpmodel --mode 0` on JetPack 7.2) and avoid `jetson_clocks`. According to Seeed Studio, the cooling of the J401 is insufficient for it and the module may be permanently damaged. The setup sets the `40W` power mode.

To set up your Seeed Studio J401 carrier board, flash it first with Seeed Studio's JetPack 7.2 image (e.g. `mfi_recomputer-orin-nx-16g-j401-7.2.0-39.2.0-2026-08-28.tar.gz` for the Orin NX 16GB) by following the [official documentation by Seeed Studio](https://wiki.seeedstudio.com/reComputer_J4012_Flash_Jetpack/#flash-jetpack) up until you reach the initial configuration setup on the board itself.

During the initial configuration setup on the board itself, ensure you have internet access via the LAN interface and configure the OS as in the table below. Note that any options that are not specifically listed in the table either have an obvious choice or are irrelevant.

| Setting | Value |
| -------- | ------- |
| Language | `English` |
| Your name | `SFG Agent` |
| Your computer's name | Should start with `sfg-` followed by a descriptive string, e.g. `sfg-go2-01` if it's the board mounted on the first Unitree Go2. |
| Pick a username | `sfg-agent` |
| Choose a password | Choose a safe, unique password. |
| Log in automatically | `yes` |
| APP partition size | Leave blank to use the maximum available size. |
| Install Chromium Browser | `no` |

Next, when presented with the desktop environment, click through the initial window popup, opting out of everything. If you are presented with the software updater dialog, **do not update/upgrade any packages**.

To set up this repository you can do one of the following:

- If you have access to the internet, you can simply execute the following inside a terminal:

    ```bash
    URL=https://github.com/sfg-autonomous-systems/sfg_seeed_studio_j401_setup.git; \
    DIR=~/Documents/sfg_seeed_studio_j401_setup; \
    git clone --recurse-submodules "${URL}" "${DIR}" && \
    sudo "${DIR}/setup" "${USER}"
    ```

- If you do not have access to the internet, you may transfer the repository via a USB stick and run the included `setup` script with sudo privileges manually.


Once the setup has finished, the device will automatically reboot. Note that it might be the case that during reboot the bootloader's boot order might attempt to first boot via IPv4 or IPv6. In that case you may change the boot order to boot from the SSD as described [here](https://docs.nvidia.com/jetson/archives/r34.1/DeveloperGuide/text/SD/Bootloader/UEFI.html#boot-order-selection).

Once you are back in the desktop environment you should be able to connect to the WiFi of your choice and manage the device remotely via SSH.

## Updating packages

Seeed Studio's image pins the NVIDIA packages (L4T, JetPack, CUDA, VPI) to the validated versions in `/etc/apt/preferences.d/99-seeed-freeze-jp.pref`, and the setup additionally pins TensorRT. To update the system, only use `sudo apt update && sudo apt upgrade`. Do not use `apt full-upgrade`/`apt dist-upgrade` and do not remove the pin files, since mixing packages from different Jetson Linux releases can break the system.
