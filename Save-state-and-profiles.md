There are two ways to keep your place in a VM.

## Save state

**Save state** in the toolbar closes the VM and remembers where it was. The next **Power on** brings it back instead of booting fresh.

Under WHPX, QEMU can't save a running guest's memory itself, so the guest hibernates: it writes its memory to its own disk and turns off. Power on resumes from that. Linux guests need the [[Guest setup for profiles]] for this.

## Profiles

Profiles are named moments you can go back to, like "clean install" or "tools set up". Each one has a screenshot, a date and an optional note.

**Saving one:** open the **Profiles** tab, type a name, click **Save profile**.

- **VM running:** everything that's open is kept. The VM closes for a moment while it saves (that's the guest hibernating), then starts again so you can keep working. These show "everything that was open".
- **VM off:** only the disk is kept, and launching it boots fresh from that disk. These show "disk only, boots fresh" and work with any guest.

**Going back:** click **Launch** on a profile. If the VM is on, the app asks first, turns it off, rolls the disk back to the profile and starts it. Anything not saved in a profile is lost, so take a profile first if you want to keep the current state too.

**Edit** changes the name and note. **Delete** removes the profile. The VM itself isn't changed.

## How it's stored

Profiles are qcow2 internal snapshots inside the VM's disk file, plus details and a screenshot in `VMs\profiles`. Deleting the disk deletes its profiles. Lots of profiles make the disk file bigger, so delete the ones you don't need.
