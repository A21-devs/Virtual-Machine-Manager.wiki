With NAT networking (the default) a VM can reach the internet, but nothing on your PC can reach the VM. Port forwarding fixes that for the services you pick: a port on your PC passes through to a port in the guest.

## Setting one up
1. Power off the VM. Hardware can't change while it runs.
2. Open the **Hardware** tab and scroll to **Port forwarding**.
3. Click a preset or **Add**:

| Button | This PC | Guest | For |
|---|---|---|---|
| SSH | 2222 | 22 | `ssh -p 2222 user@127.0.0.1` |
| RDP | 3389 | 3389 | Remote Desktop to `127.0.0.1` |
| HTTP | 8080 | 80 | a web server in the guest, open `http://127.0.0.1:8080` |
| Add | 10022 | 22 | a blank row to change |

4. Click **Save**, then power on.

A preset starts on its usual port. If that port is already in your list, set up on another VM, taken by a program on your PC or reserved by Windows, it takes the next port up that's free (a second SSH row gets 2223, RDP with Remote Desktop turned on gets 3390). The **Summary** tab lists the forwards under Network.

## Things to know
- **Only your PC can use them.** Forwards listen on 127.0.0.1, so other machines on your network can't connect to the VM through them.
- **The service has to be running in the guest.** Forwarding port 22 doesn't install SSH. On Debian or Ubuntu that's `sudo apt install openssh-server`. A guest firewall can still block it.
- **Each port on your PC can only be used once.** The same number on TCP and UDP is fine. Rows with a bad or repeated port show the problem in red and Save stays off until it's fixed.
- **"In use on this PC right now"** (amber) means another program already has that port. You can still save, but the VM won't start while the port is taken. The usual one is RDP: if Remote Desktop is turned on in Windows, 3389 is taken, so use something like 13389 instead.
- **"Kali is running and has this port"** (amber) means another VM in your library is running with a forward on the same port. Power it off to free the port, or pick a different one.
- **"Reserved by Windows, pick another port"** (amber) means Windows keeps that port for itself. See below.
- **"Kali also uses TCP 2222"** (grey) means another VM in your library forwards the same port. That's only a note: you can keep both, they just can't run at the same time. Pick a different port for one of them if you want to.
- **Only with NAT.** With Network set to Disconnected the forwards stay in the list but aren't used.

## Ports reserved by Windows
Hyper-V, which WHPX needs, and Windows' own NAT reserve blocks of ports, usually 100 at a time and mostly above 49152. Nothing is listening on them, but no program can use them either, so a forward on one of those ports can't start. The blocks are picked again when Windows restarts, so a port that worked yesterday can be reserved today.

To see the current blocks, run this in a terminal:

```
netsh int ipv4 show excludedportrange protocol=tcp
```

The easy fix is a host port below 49152, like the presets use (2222, 3389, 8080). If you want to keep the port, restarting Windows' NAT service from an admin terminal usually frees it, though the blocks can land somewhere else:

```
net stop winnat
net start winnat
```

## When it doesn't work
- **"TCP port 2222 on this PC is already in use"** when powering on: another program or another running VM has it. Change the port on the Hardware tab, or close the other thing.
- **"Kali is running and already forwards TCP port 2222"** when powering on: another VM in your library is running with the same forward. Power that one off, or give one of them a different host port.
- **"TCP port 50010 is reserved by Windows"** when powering on: see [Ports reserved by Windows](#ports-reserved-by-windows) above.
- **Connection refused or it hangs:** check the service is running in the guest and listening on the guest port (`ss -tlnp` on Linux).
- **SSH says the host key changed:** you forwarded the same port to a different VM before. Remove the old line from `%USERPROFILE%\.ssh\known_hosts`, or give each VM its own host port.

See also [[Hardware settings]] and [[Troubleshooting]].
