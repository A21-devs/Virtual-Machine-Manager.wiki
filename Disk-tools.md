The **Disk file** row on a VM's **Hardware** tab shows how much space its disk takes and has two tools: **Grow disk** and **Compact**. It shows up once the VM has been powered on at least once, since that's when the disk file is made.

After a [[linked clone|Linked clones]] that failed and couldn't move the original disk back, the row says in amber that Grow and Compact aren't possible until the disk is back in place, and both are refused until then. Restarting the app moves it back.

## What the numbers mean
VM disks are *thin*: a 64 GB disk starts out as a tiny file and only gets bigger as the guest writes to it. The bar shows how much of the full size is really used on your PC, for example "18.2 GB on this PC · up to 64 GB".

It also says when the disk has snapshots (your profiles, and a save state if there is one), and for a [[linked clone|Linked clones]] which base file it's built on.

## Grow disk
1. Power off the VM.
2. Type the new size in GB and click **Grow disk**.

That makes the disk bigger from the outside. The guest still has its old partition, so to use the new space you have to extend it inside the guest:
- **Linux:** `sudo growpart /dev/vda 1` then `sudo resize2fs /dev/vda1` (names differ by distro and disk type, check with `lsblk`)
- **Windows:** Disk Management, right-click the C: partition, **Extend Volume**

Disks can only grow. Shrinking a disk under the guest's partitions would destroy data, so the app refuses a smaller size.

## Compact
Deleting files inside the guest doesn't make the disk file smaller on its own. **Compact** rewrites the disk into a fresh file that leaves out the free space, and shows how big it was before and after.

- It takes a while for big disks, about as long as copying the file. The VM can't be started until it's done. Meanwhile the status next to its name and its row in the library say **Compacting disk** (or **Growing disk**), and Power on and the other toolbar buttons wait for it.
- It needs enough free space on your drive for a second copy of the used part of the disk, plus about 0.5 GB so the drive is never filled up. Compact checks this before it starts and tells you how much it needs and how much there is.
- Linux guests give back more space if you run `sudo fstrim -av` in the guest first.
- If the app quits or crashes in the middle, the disk itself is untouched. The half-written copy (`<disk>.compact.tmp`, next to the disk) is deleted the next time the app starts, also for a VM whose disk lives outside the VMs folder.

## When they're greyed out
- **The VM is running.** Power it off first.
- **You have unsaved changes on the Hardware tab.** Save or revert them first. Growing saves the new size into the VM's settings and reloads them.

## When they refuse
- **"Delete this VM's profiles / save state first":** qemu-img can't resize a disk that has snapshots, and compacting would drop them. Launch or delete the profiles you don't need (see [[Save state and profiles]]).
- **"This disk is a linked clone":** compacting it would copy the whole shared base into it, which makes it bigger, not smaller. Grow works.
- **"Compacting needs about X GB free on D:":** the drive the disk is on doesn't have room for the copy. Free up space there, or move the VM to a bigger drive.
