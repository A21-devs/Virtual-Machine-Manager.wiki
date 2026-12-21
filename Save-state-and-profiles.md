There are two ways to keep your place in a VM.

## Save state

**Save state** in the toolbar closes the VM and remembers where it was. The next **Power on** brings it back instead of booting fresh.

How it does that depends on the acceleration the VM is running with, which the Summary tab shows.

### With WHPX

QEMU's WHPX backend won't write a running guest's memory to disk. `savevm` is built on QEMU's migration code, and migration under WHPX fails with:

```
State blocked due to missing dirty memory tracking support
```

So the app asks the guest to hibernate itself instead: it sends `guest-suspend-disk` to `qemu-guest-agent` inside the VM, the guest writes its own memory into its own swap and powers off, and the next **Power on** is an ordinary boot that the guest resumes from. The app adds nothing to the qcow2 for this, the way the TCG path below does: the saved session sits in the guest's own swap, inside its disk.

That needs two things in the guest: the guest agent, and swap at least as big as its RAM. For Debian-based Linux guests the [[Guest setup for profiles]] command does both. A Windows guest needs the guest agent from [virtio-win](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/) and `powercfg /hibernate on` in an administrator prompt; the setup command doesn't cover Windows and that path hasn't been tested end to end yet ([#42](https://github.com/A21-devs/Virtual-Machine-Manager/issues/42)).

If the guest has no agent yet, the app says so and offers the setup command instead of failing quietly.

Once the guest has hibernated, the app remembers when, and with what hardware, until the VM runs again. The Summary tab shows a **Saved session** row while it's off, with the date it hibernated (a clone keeps its original's date, since the session on its disk is from then). The Hardware tab warns before you change processor cores, memory, the disk controller, firmware, the network card or the display adapter from what the guest hibernated with: a guest that wakes up on different hardware often fails to resume, and the session is lost. Save asks before it saves such a change. If you save one anyway, the warning stays and the Saved session row turns amber, until you change it back. To keep the session, power the VM on, let it resume, and shut it down from inside first.

### Without WHPX (TCG)

With plain emulation there is no such limit, so **Save state** is a `savevm` into the VM's own qcow2 file: RAM and disk together, under a snapshot called `vmm-quicksave`, and QEMU quits once it's written. Nothing is needed inside the guest.

The next **Power on** starts QEMU with `-loadvm` and then deletes the snapshot, so a save state is used exactly once. Loading it a second time later would throw away everything written to the disk since, which is why it goes away as soon as it's used. The Summary tab says when a VM has one, and can discard it while the VM is off.

## Profiles

Profiles are named moments you can go back to, like "clean install" or "tools set up". Each one has a screenshot, a date and an optional note.

**Saving one:** with the VM running, open the **Profiles** tab, type a name, click **Save profile**.

Everything that's open is kept. The VM closes for a moment while it saves (that's the guest hibernating), then starts again so you can keep working.

While it saves, the status next to the VM's name and its row in the library say **Saving profile**, and the toolbar buttons, the Hardware tab and the Profiles tab wait for it, even if you look at another VM in between. **Force off** still works, as the way out of a guest that never finishes. If you use it (or close QEMU's window) before the guest is done, no profile is made and the VM stays off. The half-written save is thrown away by the guest on its next boot.

Launching or deleting a profile works the same way: the other buttons wait, and the profile's row says **Launching…** or **Deleting…**, also when you come back to the Profiles tab from another VM.

**Profiles of a VM that's off:** if the VM is off when you click **Save profile**, only the disk is snapshotted (`qemu-img snapshot -c`). That takes a second, needs nothing installed in the guest and works with Windows too. It shows up as "disk only, boots fresh": launching it rolls the disk back and starts the VM from a normal boot. Good for "clean install" or "before I tried this driver" points.

If the VM was put away with **Save state** under WHPX, its disk still holds the hibernated session, so a profile taken then keeps that session: it's listed as "everything that was open", and launching it resumes it.

**Going back:** click **Launch** on a profile. If the VM is on, the app asks first, turns it off, rolls the disk back to the profile and starts it. Anything not saved in a profile is lost, so take a profile first if you want to keep the current state too.

**Edit** changes the name and note. **Delete** removes the profile. The VM itself isn't changed.

## How it's stored

Profiles are qcow2 internal snapshots inside the VM's disk file, plus details and a screenshot in `VMs\profiles`. Deleting the disk deletes its profiles. Lots of profiles make the disk file bigger, so delete the ones you don't need.

Saving a running VM (Save state, or a profile while it runs) can grow the disk file by up to the VM's memory. Before it starts, the app checks that the drive with the disk has at least half the VM's memory free plus about 0.5 GB, and if not it says how much it needs and saves nothing. A profile of a VM that is off doesn't need the room, it only marks the disk.

The check is an estimate and can be too strict. A guest that has hibernated before (or a Windows guest whose `hiberfil.sys` is already written) mostly writes into space the disk file already has, so it barely grows. When you know that's the case, click **Save anyway** on the message and the save runs without the check. If the drive does fill up partway, the save can't be resumed, so free up space instead when you can.

**Save anyway** only stays on the message while the VM is in the state it was refused in. If the VM is turned off, paused or restarted after that, the button goes away and the message says so. Save again to get a fresh check.
