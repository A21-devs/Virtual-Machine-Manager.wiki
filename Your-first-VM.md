This walks through installing a Linux distro. Windows guests work the same way.

## 1. Get an ISO

Download an installer image (Kali, Ubuntu, Linux Mint...) and put the `.iso` file in `%USERPROFILE%\VMs\ISOs`. The app lists every ISO in that folder, and picks up new ones while it's open, no restart needed.

### Or drag it onto the window

You can also drag an `.iso` from Explorer (your Downloads folder, a USB stick, anywhere) onto the app window. It asks what to do with it:

- **Copy to ISOs folder**: makes a copy, so the VM keeps working if the original is moved or deleted. Big ISOs take a minute. If an ISO with the same name and size is already there, that one is used instead of copying again.
- **Use it where it is**: no copy, the VM points at the file in its current place. If you move or delete it later, the VM shows the ISO as missing.

Either way a new VM opens on the Hardware tab with the ISO already in the CD/DVD drive and set to boot first, so you can skip to filling in the rest below.

## 2. Create the VM

Click **New** in the toolbar. The Hardware form opens for the new VM:

- **Name**: anything. It's also used for the disk file name
- **Guest OS**: Linux, Windows or Other
- **CD/DVD**: pick your ISO and leave booting from it first on
- **Processor cores** and **Memory**: half your cores and 4-8 GB is a good start. The sliders stop at what your PC has
- **Disk size**: the disk grows as the guest writes to it, so a big number doesn't use the space up front

Click **Save**.

## 3. Install the OS

Click **Power on**. The VM opens in its own window. Go through the installer like on a real PC.

The **Summary** tab shows a small live preview of the VM's screen while it runs. It refreshes every 2 seconds, and only while the app window is in front, so it costs nothing when you're working inside the VM.

Under the preview you see how much CPU and memory the VM is really using, with a graph of the last two minutes. The same CPU number shows next to the VM in the library on the left. CPU is a share of your whole PC, so a VM using one of 8 cores flat out shows about 12%.

## 4. After installing

Power the VM off, open **Hardware**, and turn off booting from the CD/DVD (or clear the ISO). Otherwise it boots the installer again instead of your new system.

## Next

- Save your work with [[Save state and profiles]]
- Tune things in [[Hardware settings]]
