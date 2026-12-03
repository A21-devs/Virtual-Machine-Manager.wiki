**Is it free?**
Yes. MIT licensed, no account, no telemetry, nothing sent anywhere.

**Is it as fast as VMware or VirtualBox?**
With WHPX on, CPU-heavy work is close. Graphics are simpler, and there's no 3D acceleration in guests.

**Does it work with WSL, Docker Desktop and Hyper-V turned on?**
Yes. It uses the same hypervisor they do.

**Can I use a disk from VMware or VirtualBox?**
Convert it with `qemu-img convert -O qcow2 old.vmdk new.qcow2`, put it in `VMs\disks`, and make a VM that uses it. Pick the same firmware (BIOS/UEFI) it had before.

**Why does saving a profile close my VM for a moment?**
Under WHPX the guest has to hibernate to save its memory. See [[Save state and profiles]].

**Can I help?**
Yes. See CONTRIBUTING.md in the repo, and the issues labelled [first issue](https://github.com/A21-devs/Virtual-Machine-Manager/labels/first%20issue).

**Does closing the window turn my VMs off?**
Not without asking. With VMs running it asks whether to keep them running in the tray or shut them down cleanly first. You can make it remember the answer, see [[Settings]]. If a profile save or disk work (clone, compact, grow) is still going, it asks about that first and can wait for it to finish.
