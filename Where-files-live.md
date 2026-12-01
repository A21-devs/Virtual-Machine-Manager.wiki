Everything is in `%USERPROFILE%\VMs` unless you picked another data folder in [[Settings]]:

```
VMs/
  vms/     one .json config per VM
  disks/   qcow2 disk images (profiles live inside these), plus .base- files for linked clones
  ISOs/    installer images
  qemu/    QEMU binaries (optional)
  profiles/ profile details and screenshots
  logs/    QEMU output for each VM, named after it
```

An ISO dropped on the window and copied into `ISOs` is written as `<name>.iso.vmm-copy` first and renamed when the copy is done. If the app is closed in the middle, the app deletes that file the next time it starts. Copies made by 0.2.0 to 0.5.0 used `<name>.iso.part` instead. Those aren't removed automatically (Firefox uses the same name for downloads), so delete any you find there by hand.

Renaming a VM on the Hardware tab moves its log and profile details along with it. Removing a VM deletes its log too, but keeps the disk.

The status bar shows the folder. Click it to open it in Explorer.

## Backing up a VM
Power it off, then copy its `vms\<name>.json` and `disks\<name>.qcow2`. To restore, put them back and the VM shows up in the library.

A [[linked clone|Linked clones]] also needs the read-only `.base-` file its disk is built on. Back that up too, and keep it in the same folder, the disks point at it by its full path.

## VMs from the old PowerShell version
They use the same folder and JSON format, so they show up on their own.
