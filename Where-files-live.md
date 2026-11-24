Everything is in `%USERPROFILE%\VMs`:

```
VMs/
  vms/     one .json config per VM
  disks/   qcow2 disk images (profiles live inside these)
  ISOs/    installer images
  qemu/    QEMU binaries (optional)
  profiles/ profile details and screenshots
  logs/    QEMU output for each VM
```

The status bar shows the folder. Click it to open it in Explorer.

## Backing up a VM
Power it off, then copy its `vms\<name>.json` and `disks\<name>.qcow2`. To restore, put them back and the VM shows up in the library.

## VMs from the old PowerShell version
They use the same folder and JSON format, so they show up on their own.
