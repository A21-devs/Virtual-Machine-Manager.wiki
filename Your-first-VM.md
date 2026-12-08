This walks through installing a Linux distro. Windows guests work the same way.

## 1. Get an ISO

Download an installer image (Kali, Ubuntu, Linux Mint...) and put the `.iso` file in `%USERPROFILE%\VMs\ISOs`. The app lists every ISO in that folder, and picks up new ones while it's open, no restart needed.

### Or drag it onto the window

You can also drag an `.iso` from Explorer (your Downloads folder, a USB stick, anywhere) onto the app window. It asks what to do with it:

- **Copy to ISOs folder**: makes a copy, so the VM keeps working if the original is moved or deleted. Big ISOs take a minute. If an ISO with the same name and size is already there, that one is used instead of copying again. The copy checks first that the drive with the ISOs folder has room for it plus about 0.5 GB, and if not it says how much it needs, so you can free up space or pick **Use it where it is** instead.
- **Use it where it is**: no copy, the VM points at the file in its current place. If you move or delete it later, the VM shows the ISO as missing.

Either way the new VM wizard opens with that ISO already picked, so you can skip ahead to the second step below.

## 2. Create the VM

Click **New** in the toolbar. A short wizard opens:

1. **Installer**: pick your ISO from the list (everything in the ISOs folder), or **Browse** for one somewhere else. You can also pick no installer and add one later.
2. **Type**: Kali, Parrot, Linux Mint, Ubuntu, Debian, Windows 10, Windows 11 or Other. It's guessed from the ISO's file name, so usually it's already right. The type only sets the starting hardware:
   - Linux types get virtio disk and network, which are the fastest
   - Windows types get a SATA disk and an Intel E1000 network card, because the Windows installer can't see virtio disks without extra drivers. Windows 11 also gets UEFI
3. **Name**: anything Windows allows in a file name. The disk file gets the same name.

Click **Create**. The VM shows up in the library with the ISO in its CD/DVD drive, set to boot first. Everything the wizard picked can be changed later on the **Hardware** tab (see [[Hardware settings]]). The disk grows as the guest writes to it, so a big disk size doesn't use the space up front.

## 3. Install the OS

Click **Power on**. The VM opens in its own window. Go through the installer like on a real PC.

The **Summary** tab shows a small live preview of the VM's screen while it runs. It refreshes every 2 seconds, and only while the app window is in front, so it costs nothing when you're working inside the VM.

Under the preview you see how much CPU and memory the VM is really using, with a graph of the last two minutes. The same CPU number shows next to the VM in the library on the left. CPU is a share of your whole PC, so a VM using one of 8 cores flat out shows about 12%.

## 4. After installing

Power the VM off, open **Hardware**, and turn off booting from the CD/DVD (or clear the ISO). Otherwise it boots the installer again instead of your new system.

## Next

- Save your work with [[Save state and profiles]]
- Tune things in [[Hardware settings]]
