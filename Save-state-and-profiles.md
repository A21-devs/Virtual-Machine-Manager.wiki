There are two ways to keep your place in a VM.

## Save state

**Save state** in the toolbar closes the VM and remembers where it was. The next **Power on** brings it back instead of booting fresh.

Under WHPX, QEMU can't save a running guest's memory itself, so the guest hibernates: it writes its memory to its own disk and turns off. Power on resumes from that. Linux guests need the [[Guest setup for profiles]] for this.

## Profiles

Profiles are named moments you can go back to, like "clean install" or "tools set up". Each one has a screenshot, a date and an optional note.

**Saving one:** with the VM running, open the **Profiles** tab, type a name, click **Save profile**.

Everything that's open is kept. The VM closes for a moment while it saves (that's the guest hibernating), then starts again so you can keep working.

While it saves, the status next to the VM's name and its row in the library say **Saving profile**, and the toolbar buttons, the Hardware tab and the Profiles tab wait for it, even if you look at another VM in between. **Force off** still works, as the way out of a guest that never finishes. If you use it (or close QEMU's window) before the guest is done, no profile is made and the VM stays off. The half-written save is thrown away by the guest on its next boot.

Launching or deleting a profile works the same way: the other buttons wait, and the profile's row says **Launching…** or **Deleting…**, also when you come back to the Profiles tab from another VM.

**Profiles of a VM that's off:** if the VM is off when you click **Save profile**, only the disk is snapshotted (`qemu-img snapshot -c`). That takes a second, needs nothing installed in the guest and works with Windows too. It shows up as "disk only, boots fresh": launching it rolls the disk back and starts the VM from a normal boot. Good for "clean install" or "before I tried this driver" points.

If the VM was put away with **Save state** under WHPX, its disk still holds the hibernated session, so a profile taken then resumes that session even though it's listed as disk only ([#97](https://github.com/A21-devs/Virtual-Machine-Manager/issues/97)).

**Going back:** click **Launch** on a profile. If the VM is on, the app asks first, turns it off, rolls the disk back to the profile and starts it. Anything not saved in a profile is lost, so take a profile first if you want to keep the current state too.

**Edit** changes the name and note. **Delete** removes the profile. The VM itself isn't changed.

## How it's stored

Profiles are qcow2 internal snapshots inside the VM's disk file, plus details and a screenshot in `VMs\profiles`. Deleting the disk deletes its profiles. Lots of profiles make the disk file bigger, so delete the ones you don't need.
