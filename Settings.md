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
