Clone makes a copy of a VM, so you can try something risky on the copy or keep one setup and branch off it.

## Making one
1. Power off the VM. Clone is greyed out while it runs.
2. Click **Clone** in the toolbar.
3. Give the copy a name. It starts as "*name* copy".
4. Pick **Linked clone** or **Full clone** and click **Clone**.

The new VM shows up in the library and gets selected. Its disk goes in the `disks` folder as *new name*.qcow2.

If you have unsaved changes on the Hardware tab, save or revert them first. The copy is made from the saved settings.

## Linked or full?

| | Linked clone | Full clone |
|---|---|---|
| Time | A second or two | As long as copying the whole disk |
| Space | Almost none at first, grows as either VM changes things | The same as the original disk |
| Depends on | A shared base file that both VMs read | Nothing, it's on its own |
| Profiles on the original | Not allowed, delete them first | Fine, the copy just doesn't get them |

**How linked clones work:** the original disk is renamed to *name*.base-*something*.qcow2 and made read-only. Then the original VM and the copy each get a small new disk that only stores their own changes on top of that base. Neither VM can change the base, so they don't affect each other.

Pick **full** when you want to move the copy to another PC, or keep it after deleting the original's files.

## Things to know
- **Don't move, rename or delete the `.base-` file.** Both VMs need it. Removing a VM from the library keeps its disk, and the base stays too.
- **A linked clone of a VM with profiles is refused.** The profiles live inside the disk and would get stuck in the read-only base. Delete them or make a full clone. Same for a save state made without Hyper-V acceleration (TCG). The clone dialog knows this before you click Clone: for such a VM it picks **Full clone** and greys out Linked clone with the reason under it.
- **A full clone checks for room first.** It needs free space on the drive with your VMs folder for a copy of the used part of the disk, plus about 0.5 GB. The clone dialog shows the numbers under **Full clone** ("About 18 GB, 40 GB free on C:."), and in red when it won't fit. The check runs again when you click Clone, since the free space can change in between. A full clone of a linked clone also copies its base, so it needs room for both.
- **Profiles stay with the original.** The copy starts with none.
- **A clone of a hibernated VM gets its saved session.** If the original was put away with **Save state** and the guest hibernated, the copy's disk holds that session too, so its first power on resumes what was open. The clone dialog says so, and the copy's Summary tab shows the saved session like the original's. Change memory or cores on the copy only after that first boot, or the resume can fail. See [[Save state and profiles]].
- **Port forwards are copied to free host ports.** If the original forwards 2222 to SSH, the copy gets 2223, so both can run at the same time. Check the Hardware tab of the copy. See [[Port forwarding]].
- **Auto-start is off for the copy**, even if it's on for the original.
- While a clone is being made, the original can't be started or changed. Its status and library row say **Cloning** until it's done.
- **If the app quits or crashes in the middle of a clone**, the next start puts it right. A half-made full copy is deleted. A linked clone that hadn't finished moves the original disk back from the `.base-` file, so the original VM is exactly as before. If it got far enough that the original already runs on top of the base, that part is kept and only the unfinished copy is removed. Either way a message at startup names the copy that wasn't made, so you know to clone again. It stays until you click it.
- **If a linked clone fails and the original disk can't be moved back right away** (something still has a file open), the error says to restart the app. Until then that VM won't power on, because with no disk in place it would start on a blank one. The restart moves the disk back. If even that can't, a red message at startup says which `.base-` file to move back to where, with a **Show in folder** button that opens Explorer on it, and the VM stays blocked until it's there. While it's blocked, **Power on** is greyed out (hover it for the reason) and the VM's Summary tab starts with an amber line that says what to do. **Clone**, **Grow disk** and **Compact**, and saving, launching or deleting a profile, are blocked the same way. The Hardware tab's Disk file row says so in amber instead of showing the disk's size.
- **The clone dialog has Show in folder** when this happens, so you can see the `.base-` file it's talking about without the restart.
- **The guest doesn't know it was copied.** Both VMs have the same hostname, and Windows guests the same computer name and SID. Change the hostname in the copy if both will be on at once.

See also [[Where files live]] and [[Hardware settings]].
