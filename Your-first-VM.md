This walks through installing a Linux distro. Windows guests work the same way.

## 1. Get an ISO

Download an installer image (Kali, Ubuntu, Linux Mint...) and put the `.iso` file in `%USERPROFILE%\VMs\ISOs`. The app lists every ISO in that folder.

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

## 4. After installing

Power the VM off, open **Hardware**, and turn off booting from the CD/DVD (or clear the ISO). Otherwise it boots the installer again instead of your new system.

## Next

- Save your work with [[Save state and profiles]]
- Tune things in [[Hardware settings]]
