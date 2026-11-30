## 1. Turn on Windows Hypervisor Platform

This lets QEMU use the same hypervisor as Hyper-V, WSL and Docker Desktop, so VMs run at close to native speed.

1. Press Start and type **Turn Windows features on or off**.
2. Tick **Windows Hypervisor Platform**.
3. Click OK and restart when asked.

If you skip this, VMs still run, but with plain emulation (TCG), which is many times slower. The status bar at the bottom of the app says which one you're on. **Hyper-V acceleration (WHPX)** is the one you want.

## 2. Install QEMU

Download the 64-bit installer from [qemu.weilnetz.de/w64](https://qemu.weilnetz.de/w64/) and install it with the defaults. The app looks for QEMU in `%USERPROFILE%\VMs\qemu` first (if you'd rather keep a portable copy there), then in `C:\Program Files\qemu`, then in every folder on your PATH, so a QEMU from scoop or MSYS2 is found without any setup. Installed it somewhere else? Pick its `qemu-system-x86_64.exe` in [[Settings]]. The status bar shows the version it found.

## 3. Install the app

1. Download `Virtual-Machine-Manager-Setup-<version>.exe` from the [latest release](https://github.com/A21-devs/Virtual-Machine-Manager/releases/latest).
2. Run it. It installs for your Windows user only, so it doesn't need admin. You can change the install folder.
3. The installer isn't code signed yet. If SmartScreen says "Windows protected your PC", click **More info**, then **Run anyway**.

## Updating

Download the newer installer and run it over the old one. Your VMs are in a separate folder (see [[Where files live]]) and aren't touched.

## Uninstalling

Settings > Apps > Virtual Machine Manager > Uninstall. This removes the app only. Your `VMs` folder stays. Delete it yourself if you want the disks gone.
