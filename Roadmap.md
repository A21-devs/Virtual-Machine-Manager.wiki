What's done, what's being worked on, and what's only an idea. This page is updated when a release ships.

Want something that isn't here? Post it in [Discussions > Ideas](https://github.com/A21-devs/Virtual-Machine-Manager/discussions/categories/ideas). If it fits, it becomes an issue and moves to **Next**.

## Shipped

**[0.12.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.12.0)** (December 2026)
- **Save anyway** when the free space check refuses a save of a running VM (see [[Save state and profiles]])
- Show in folder in the clone dialog when a linked clone can't put the disk back, and profiles and Clone say why a VM in that state is blocked (see [[Linked clones]])

**[0.11.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.11.0)** (December 2026)
- ISO copies and saves of a running VM check the drive has room first (see [[Your first VM]], [[Save state and profiles]])
- The port forward editor names the running VM that has a port (see [[Port forwarding]])
- A VM whose disk isn't back after a failed linked clone can't be powered on and says why, with Show in folder at startup (see [[Linked clones]])

**[0.10.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.10.0)** (December 2026)
- Compact and full clones check the drive has room before they start (see [[Disk tools]], [[Linked clones]])
- Port forwards point out other VMs on the same port, and presets start on a free one (see [[Port forwarding]])

**[0.9.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.9.0)** (December 2026)
- Port forwards on a port Windows reserves say so instead of "in use" (see [[Port forwarding]])
- A linked clone that didn't happen is named at startup, and a failed one can't leave a VM on a blank disk (see [[Linked clones]])
- Don't quit after a profile save boots the VM back up

**[0.8.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.8.0)** (December 2026)
- Shut down and quit can wait another minute for a slow guest, and says which VMs are already off (see [[Settings]])
- A clone or compact cut off by a quit or crash is cleaned up or put right at the next start (see [[Linked clones]], [[Disk tools]])

**[0.7.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.7.0)** (December 2026)
- Quitting asks before cutting off a profile save or disk work, and can wait for it (see [[Settings]])
- The toolbar, library and tray show what each VM is busy with

**[0.6.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.6.0)** (December 2026)
- Clearer, safer profile saves: no broken profile from a save that was forced off (see [[Save state and profiles]])
- Half-copied ISOs are cleaned up at the next start

**[0.5.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.5.0)** (November 2026)
- Profiles of a powered-off VM: disk only, any guest (see [[Save state and profiles]])
- Sound: Intel HD Audio through your PC's speakers (see [[Hardware settings]])

**[0.4.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.4.0)** (November 2026)
- Settings page: move the data folder, use a QEMU from anywhere (see [[Settings]])
- Closing the window with VMs running asks first, and VMs can keep running in the tray (see [[Settings]])
- Keyboard shortcuts (see [[Keyboard shortcuts]])

**[0.3.0](https://github.com/A21-devs/Virtual-Machine-Manager/releases/tag/v0.3.0)** (November 2026)
- New VM wizard with OS presets guessed from the ISO name (see [[Your first VM]])
- Port forwarding with presets (see [[Port forwarding]])
- Full and linked clones (see [[Linked clones]])
- Disk tools: see real disk usage, grow, compact (see [[Disk tools]])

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
- [#97](https://github.com/A21-devs/Virtual-Machine-Manager/issues/97) Remember when a VM was put away with a hibernate save state
- [#68](https://github.com/A21-devs/Virtual-Machine-Manager/issues/68) TPM and Secure Boot for Windows 11 guests

Smaller fixes and polish are in the [open issues](https://github.com/A21-devs/Virtual-Machine-Manager/issues).

## Ideas (not committed)

These would be good, but nobody is working on them yet. Help is welcome on any of them.

- [#42](https://github.com/A21-devs/Virtual-Machine-Manager/issues/42) Profiles that keep open apps on Windows guests
- [#41](https://github.com/A21-devs/Virtual-Machine-Manager/issues/41) Install with winget
- [#28](https://github.com/A21-devs/Virtual-Machine-Manager/issues/28) Guest setup for Fedora, Arch and btrfs
- Code-signed installer, so SmartScreen stops warning
- USB device passthrough
- [#105](https://github.com/A21-devs/Virtual-Machine-Manager/issues/105) A microphone for the guest

## Won't do

- macOS guests (Apple's license only allows them on Apple hardware)
- A Linux or macOS version of the app: it's built around WHPX, which is Windows only
