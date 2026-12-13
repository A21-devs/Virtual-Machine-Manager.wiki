Hardware can only be changed while the VM is off. If you have unsaved edits, Power on is blocked until you save or discard them, so a VM never starts with half-applied settings.

## General
| Setting | What it does |
|---|---|
| Name | Shown in the library. Also the base name of the disk file |
| Guest OS | Linux, Windows or Other. Used for defaults and the icon |

## Processors and memory
| Setting | Advice |
|---|---|
| Processor cores | Up to the number of threads on your PC. Half is a safe default |
| Memory | Leave a few GB for Windows itself. 4 GB is enough for most Linux desktops, 8 GB for Windows 11 |

## Storage
| Setting | Advice |
|---|---|
| Disk size | Only used when the disk file is first created. It's a qcow2 file that grows as needed. Once the file exists the field is locked and shows the disk's real size: use **Grow** under Disk file to make it bigger. The Summary tab reads the size from the file too |
| Disk controller | **VirtIO** is fastest. Keep **IDE** for a guest that was installed on IDE, switching can stop it from booting. Windows needs VirtIO drivers to use a VirtIO disk |
| CD/DVD | An ISO from your ISOs folder, and whether to boot from it first |

## Display and network
| Setting | What it does |
|---|---|
| Graphics adapter | The virtual GPU. QXL or virtio work well for Linux, standard VGA is the most compatible |
| Window backend | How QEMU draws the VM window: SDL, GTK, or auto. Try the other one if the window misbehaves |
| Network | **NAT**: the VM gets internet through your PC and can't be reached from your network. **None**: no network |
| Network adapter | The virtual network card. virtio-net is fastest, e1000 works in almost every guest without drivers |
| Port forwarding | Reach services in the guest from your PC, like SSH or RDP. Only with NAT. See [[Port forwarding]] |

## Sound and startup
| Setting | What it does |
|---|---|
| Sound | Adds an Intel HD Audio card to the VM, played through your PC's default output (DirectSound). Off by default. It's speakers only, the guest gets no microphone. Windows and most Linux desktops have the driver built in. Takes effect the next time the VM starts |
| Start this VM automatically | Powers the VM on when the app opens. Several VMs marked this way start one after another, not all at once |
| Resume its saved state if it has one | Only available with auto-start on. If the VM has a save state from **Save state**, it's restored instead of booting fresh, same as answering Resume on Power on. A guest that hibernated through the guest agent resumes on its own either way, see [[Save state and profiles]] |

If a VM with Sound on won't start because QEMU can't open your PC's sound output (no output device, some Remote Desktop sessions), the error says so. Turn Sound off and it starts without audio.

If a VM can't start (QEMU missing, disk gone), the app tells you once the window is up and carries on with the next one. The Summary tab shows a **Startup** row so you can see which VMs are set to start with the app.

## Advanced
| Setting | What it does |
|---|---|
| Firmware | BIOS or UEFI. Windows 11 needs UEFI. Don't switch it after installing |
| Acceleration | Auto uses WHPX when it's available and falls back to TCG. Force TCG only to work around a guest that crashes under WHPX |
| Extra QEMU arguments | Added to the end of the QEMU command line, for things the form doesn't cover |

### Extra QEMU arguments
Arguments are split at spaces. Put anything with a space in it in double quotes, and the quotes can start in the middle of an option:

```
-drive file="C:\My VMs\data.qcow2",if=virtio
```

For a quote QEMU should see itself (kernel parameters in `-append`, for example), write `\"`. Any other backslash is kept as it is, so Windows paths need no escaping. A quote that's never closed shows a message under the field and Save stays off until it's fixed.
