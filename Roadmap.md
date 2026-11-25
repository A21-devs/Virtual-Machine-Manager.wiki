What's done, what's being worked on, and what's only an idea. This page is updated when a release ships.

Want something that isn't here? Post it in [Discussions > Ideas](https://github.com/A21-devs/Virtual-Machine-Manager/discussions/categories/ideas). If it fits, it becomes an issue and moves to **Next**.

## Shipped

**[0.2.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.2.0)** (November 2026)
- Auto-start chosen VMs when the app opens, optionally resuming their save state
- New ISOs show up without a restart, drag and drop an ISO onto the window (see [[Your first VM]])
- Live screen preview in the Summary tab
- CPU and memory use for running VMs

**[0.1.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.1.0)** (November 2026)
- VM library, power on / suspend / restart / shut down / force off
- Hardware editor, locked while a VM runs
- Save state and Profiles with Launch (see [[Save state and profiles]])
- Log tab
- Windows installer

## Next

Committed and being built, roughly in this order. Each one links to its issue.

- [#55](https://github.com/A21-devs/Virtual-Machine-Manager/issues/55) Click the live preview to bring the VM window to the front
- [#10](https://github.com/A21-devs/Virtual-Machine-Manager/issues/10) Port forwarding (SSH / RDP into a VM)
- [#11](https://github.com/A21-devs/Virtual-Machine-Manager/issues/11) Linked clones
- [#12](https://github.com/A21-devs/Virtual-Machine-Manager/issues/12) New VM wizard with OS presets
- [#13](https://github.com/A21-devs/Virtual-Machine-Manager/issues/13) Disk tools: grow and compact
- [#14](https://github.com/A21-devs/Virtual-Machine-Manager/issues/14) Settings page: data folder and QEMU location
- [#15](https://github.com/A21-devs/Virtual-Machine-Manager/issues/15) Tray icon, VMs keep running when the window closes
- [#16](https://github.com/A21-devs/Virtual-Machine-Manager/issues/16) Keyboard shortcuts
- [#17](https://github.com/A21-devs/Virtual-Machine-Manager/issues/17) Profiles of a powered-off VM (disk only, any guest)
- [#18](https://github.com/A21-devs/Virtual-Machine-Manager/issues/18) Sound

Smaller fixes and polish are in the [open issues](https://github.com/A21-devs/Virtual-Machine-Manager/issues).

## Ideas (not committed)

These would be good, but nobody is working on them yet. Help is welcome on any of them.

- [#42](https://github.com/A21-devs/Virtual-Machine-Manager/issues/42) Profiles that keep open apps on Windows guests
- [#41](https://github.com/A21-devs/Virtual-Machine-Manager/issues/41) Install with winget
- [#28](https://github.com/A21-devs/Virtual-Machine-Manager/issues/28) Guest setup for Fedora, Arch and btrfs
- Code-signed installer, so SmartScreen stops warning
- USB device passthrough

## Won't do

- macOS guests (Apple's license only allows them on Apple hardware)
- A Linux or macOS version of the app: it's built around WHPX, which is Windows only
