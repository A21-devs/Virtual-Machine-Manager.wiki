Open Settings with the gear button at the right end of the toolbar.

## Data folder
Where everything lives: VM configs, disks, ISOs, logs and profile screenshots. It's `%USERPROFILE%\VMs` unless you change it. See [[Where files live]] for what's inside.

- Type a full path (like `D:\VMs`) or click **Browse**. The folder is created if it doesn't exist, and the app checks it can write there before saving.
- The new folder is used **after a restart**. Settings offers **Restart now**, which is refused while VMs are running, since restarting would cut them off. Pick **Later** and Settings keeps reminding you the folder isn't in use yet.
- **Files are not moved.** To take your VMs along, power them off, close the app, and move the `vms`, `disks`, `ISOs` and `profiles` folders yourself before restarting.
- If the folder can't be reached at startup (an unplugged drive, say), the app uses the default folder for that run and tells you. Your setting stays as it was.

Settings themselves are stored in `settings.json` in the app's own folder under `%APPDATA%`, not in the data folder, since they say where the data folder is.

## QEMU
Leave it empty and the app finds QEMU itself: first in the data folder's `qemu\` directory, then in `C:\Program Files\qemu`.

If QEMU is somewhere else, pick its `qemu-system-x86_64.exe`. The path is checked as you type and shows the QEMU version when it works. Save stays off while it doesn't. The new QEMU is used from the next **Power on**, no restart needed. VMs that are already running keep the QEMU they started with.

If a QEMU path is set and that file later disappears, the app doesn't quietly switch to another QEMU. The status bar says QEMU is missing until you fix the path or clear it.

## When I close the window with VMs running
- **Ask every time** (the default): closing asks whether to keep the VMs running in the tray or shut them down and quit. Tick *Don't ask again* to save your answer here.
- **Keep them running in the tray:** the window goes away, the VMs keep running. Click the tray icon to get the window back. On Windows 11 the icon may be behind the **^** next to the clock at first, drag it onto the taskbar to keep it visible.
- **Shut them down and quit:** every guest gets the power button (like **Shut down**), paused ones are resumed first. The window goes to the tray while it waits. A guest that's still running after a minute gets a question: *Wait another minute*, *Force off and quit*, or *Don't quit*. It says which VMs are already off. *Don't quit* keeps the app open, but it can't undo the shutdown the guests were already asked for. If the app couldn't reach a guest to ask it at all, the question says so and only offers *Force off and quit* or *Don't quit*.

With no VMs running, closing the window just quits, unless something is still working on a VM (a profile save, launch or delete, or a clone, compact or disk grow). Then it says which VM is busy and what quitting now would leave behind, and offers **Quit when it's done**, **Quit anyway** or **Cancel**. Waiting puts the window in the tray, and the tray menu has **Quit now** and **Don't quit** until the work is done. After that the usual question about running VMs still comes up, because a profile save starts the VM again. With *Keep them running in the tray* the work just keeps going in the tray.

The tray icon's menu lists running VMs with **Save state**, **Shut down** and **Force off** for each (and **Resume** for a paused one), and **Quit**, which asks the same questions as closing. **Save state** does the same as the toolbar button (see [[Save state and profiles|Save-state-and-profiles]]). The window stays in the tray unless the save needs an answer: the guest setup dialog, *Save anyway* when the free space check refuses, or an error bring it back. While the guest hibernates its name says *(saving state)* and **Save state** is greyed out. While a VM has a profile save or delete going, its name says so (for example *Kali (saving profile)*) and **Shut down** is greyed out, since pressing the power button during the save could turn the hibernate into a plain shutdown. **Force off** stays, it's the way out of a save that's stuck.

**Shut them down and quit** waits for a profile save to finish before pressing a VM's power button, and after a session save it also waits for the guest to be back up (its guest agent answering), so the press isn't lost while the guest is still resuming.

Changing the data folder needs a restart, and the restart is refused while a VM is running or still has work going.
