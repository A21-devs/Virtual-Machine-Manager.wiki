Start with the VM's **Log** tab. It shows QEMU's own output, which usually says exactly what went wrong.

## The status bar says TCG, not WHPX
Windows Hypervisor Platform isn't on. See [[Installing]]. If it is on and you still get TCG, check that virtualization (AMD-V / Intel VT-x) is enabled in your BIOS.

## QEMU not found
Install QEMU to `C:\Program Files\qemu` (see [[Installing]]) or copy its files into `%USERPROFILE%\VMs\qemu`, then restart the app. If it's installed somewhere else, pick it in [[Settings]]. If you set a QEMU path there and moved or uninstalled that QEMU, fix or clear the path. It doesn't look on PATH yet.

## The VM boots the installer again after installing
Turn off booting from the CD/DVD in Hardware, or clear the ISO.

## The VM window is black or stuck
Try the other **Window backend** (SDL / GTK) and a different **Graphics adapter**. Some installers (Kali's speech-enabled one, for example) wait on a prompt that's easy to miss.

## Lines like "failed to get xsave state" in the log
Harmless with WHPX on some AMD CPUs. Ignore them.

## "QEMU cannot save RAM state while using WHPX acceleration"
That's a QEMU limit. Profiles and Save state get around it by hibernating the guest, after the [[Guest setup for profiles]].

## Saving a profile says the guest agent isn't answering
The guest setup hasn't been done, or the VM wasn't restarted after it. See [[Guest setup for profiles]].

## A profile save "did not finish saving within 5 minutes"
The guest didn't turn off after hibernating. Look at its window, it usually shows why (often not enough swap).

## Save state says the VM "didn't finish saving"
Same thing from the toolbar: the guest took the hibernate request but was still running 5 minutes later. It keeps running and Save state can be tried again. Inside the guest, `journalctl -b -u systemd-hibernate.service` says why it didn't hibernate. If the guest does turn itself off later, the save went through after all and Power on resumes it.

## Save state says the save was interrupted
The VM was turned off (Force off, or QEMU's window closed) while the guest was still writing its hibernation image. The guest throws a half-written image away, so the next Power on is a normal boot.

Still stuck? [Open an issue](https://github.com/A21-devs/Virtual-Machine-Manager/issues/new) and paste the Log tab's contents.

## "Saving the running session needs about X GB free"
The drive with the VM's disk is too full for a save of the running VM. Nothing was saved and the VM keeps running. Free up space on that drive, or power the VM off and take a profile then. That one only keeps the disk, not what was open, but needs almost no room.

## An ISO copied into the ISOs folder takes a few seconds to show up
While Explorer is still copying a file into the ISOs folder, the app leaves it out of the list, so a half-copied ISO can't be picked. It shows up about 10 seconds after the copy is done. A copy that stalls for longer than that (a slow USB stick, a network share) can show up early, so wait for Explorer to finish before you boot from it. Dropping the ISO on the app's window doesn't have this problem, the app copies it under a temporary name.

## Reporting a bug
Open an issue with the bug report form. It asks for the app version and the QEMU version, both are at the left of the status bar (for example `v0.5.0` and `QEMU 11.1.0`). The VM's Log tab has QEMU's own output, paste the end of it if a VM won't start.
