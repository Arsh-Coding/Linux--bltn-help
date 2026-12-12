# Linux Doubt Sessions

Questions I ask while learning, with the answers. Any new command from here also goes into [linux-commands.md](linux-commands.md).

| # | Date | Topic | Phase |
|---|---|---|---|
| 1 | 2026-11-22 | `upower -b` vs `upower -i $(upower -e \| grep BAT)` | Saved commands (battery) |
| 2 | 2026-11-22 | Why does Ubuntu take ~1 minute to reach the login prompt? | Phase 1 |
| 3 | 2026-11-22 | If the old partitions are mounted read-only, can I still open the files? | Phase 1 (storage) |
| 4 | 2026-11-22 | What is `du`? | Phase 1 |
| 5 | 2026-11-22 | What does `sudo ncdu -r /mnt/sda2` do? | Phase 1 (storage) |
| 6 | 2026-11-22 | How do I zoom in / out? | Phase 1 (console) |
| 7 | 2026-11-22 | I can't scroll up on the Dell, long output is lost | Phase 1 (console) |
| 6 | 2026-11-22 | ncdu shows my files but won't open them. If I close it, does it rescan? | Phase 1 (storage) |
| 7 | 2026-11-22 | Where does `sudo ncdu -o ~/old-disk.json /mnt` save the file? | Phase 1 (storage, permissions) |
| 8 | 2026-11-22 | Are you about to format or delete the old disk? | Phase 1 (storage) |
| 9 | 2026-11-22 | How do I see the folder names on each old partition? | Phase 1 (navigation) |
| 10 | 2026-11-22 | I opened my old files with `vi file.txt`. How do I list everything on the old disk? | Phase 1 (navigation, vi) |
| 11 | 2026-11-22 | What's the harm if my Wi-Fi MAC address leaks? | Phase 2 (networking, privacy) |
| 12 | 2026-11-22 | What does "heartbeat.service: Consumed 1.485s CPU time over 17min wall clock time, 3.4M memory peak" mean? | Phase 1 (services) |
| 13 | 2026-11-22 | `touch api/server.js`: "No such file or directory" | Phase 1 (files, paths) |
| 14 | 2026-11-24 | In `chmod u+x`, what does `u` stand for? | Phase 1 (permissions) |
| 15 | 2026-11-24 | What is `stat`? | Phase 1 (permissions) |
| 16 | 2026-11-28 | My umask is `0002`. What if it were `0001` or any other number? | Phase 1 (permissions) |
| 17 | 2026-11-30 | Can I SSH into the Dell from my office Wi-Fi if it's on? | Phase 2 (networking, SSH) |
| 18 | 2026-12-03 | I typed a passphrase in `ssh-keygen` by mistake. What is it, and can I delete it? | Phase 2 (SSH keys) |
| 19 | 2026-12-08 | Why use PowerShell when I have Git Bash? | Phase 2 (SSH, Windows) |
| 20 | 2026-12-08 | `ssh atrocity@192.168.1.11` times out. How do I find the Dell's IP? | Phase 2 (networking, SSH) |
| 21 | 2026-12-08 | Is `192.168.1.8` the router's IP or my Wi-Fi IP? | Phase 2 (networking) |
| 22 | 2026-12-10 | What is `dig`? | Phase 2 (networking, DNS) |

---

## 1. Why does `upower -b` give the same result as the long battery command?

Question: I use `upower -i $(upower -e | grep BAT)` for battery status, but `upower -b` shows the same output. What's the difference?

Answer: They end up at the same information, they just get there differently.

- `upower -b` (`--battery`) is a built-in option that prints full details for every battery device. One step, no searching.
- The long version does it manually in three steps: list all power devices (`-e`), keep only the battery line (`grep BAT`), then show details for that one device (`-i`).

| | `upower -i $(upower -e \| grep BAT)` | `upower -b` |
|---|---|---|
| How it works | You find the battery path, then ask about it | upower finds batteries itself |
| Battery not named `BAT...` (e.g. `CMB0`) | Breaks, `grep` finds nothing | Still works |
| Laptop with two batteries | `-i` expects one device path | Shows all of them |
| Availability | Works on any upower version | Newer versions only (older ones say "Unknown option") |

Verdict: use `upower -b` day to day. Keep the long version in your head anyway, because the pattern inside it is used everywhere in Linux:

- `|` (pipe) sends one command's output into another
- `grep` filters lines
- `$( ... )` runs a command and pastes its result into another command

Related options:

```bash
upower -e        # list every power device path (battery, AC adapter, etc.)
upower -d        # dump details for ALL devices, not just the battery
upower -v        # show upower version
upower --help    # list every option (this is how you discover things like -b)
```

Lesson: I found `-b` myself by reading `man upower`. When you find a long command online, check `man command` or `command --help`. There's often a built-in shortcut.

Source: [upower(1) man page](https://man.archlinux.org/man/upower.1)

---

## 2. Why does Ubuntu take ~1 minute to reach the login prompt, slower than Windows?

Question: The Dell takes a full minute to show the `login:` prompt. Why is it slower than Windows startup?

Answer: Ubuntu Server isn't slow by nature. A healthy install on this hardware should reach `login:` in roughly 10 to 30 seconds. A full minute usually means one thing is waiting for something, often on a timer.

Why Windows feels faster:

- Fast Startup: Windows "Shut down" doesn't fully shut down by default. It hibernates the core of the system to disk and resumes it next time. Ubuntu does a real cold boot every time.
- Different hardware: the Acer is likely newer and on an SSD. The Dell is older, and may have a spinning hard disk (HDD).

Usual suspects on Ubuntu Server:

| Suspect | Sign | Typical delay |
|---|---|---|
| Waiting for network (`systemd-networkd-wait-online`) | Boot screen shows "A start job is running for Wait for Network to be Configured" | Up to 2 minutes |
| GRUB menu countdown | A menu with "Ubuntu / Advanced options" sits on screen before booting | Up to 30 seconds |
| Old hard disk (HDD) | `lsblk -d -o NAME,ROTA` shows `ROTA 1` | Everything is slower |
| BIOS / POST | Dell logo stays a long time before anything else appears | Varies |

Don't guess, measure. systemd records how long every step of boot took:

```bash
systemd-analyze                        # total boot time, split into stages
systemd-analyze blame | head -n 15     # 15 slowest services
systemd-analyze critical-chain         # the chain that actually delayed the login prompt
lsblk -d -o NAME,ROTA,SIZE,MODEL       # disk type: ROTA 1 = HDD, 0 = SSD
```

Reading the output:

- `systemd-analyze` splits the time into `firmware` (BIOS), `loader` (GRUB), `kernel` and `userspace` (services). Whichever is biggest is where to dig.
- `blame` lists services from slowest to fastest. Services start in parallel, so a slow one doesn't always delay boot.
- `critical-chain` shows the path that really held up boot. `@` = when that unit was ready, `+` = how long it took itself. Look for the biggest `+`.

Perspective: servers rarely reboot, so a slow boot isn't urgent. It's still a good exercise in finding a problem with data instead of guessing.

Status: solved. Boot went from ~2 minutes to ~4 seconds after one line in netplan.

Update: `ip addr` shows the Ethernet port `enp2s0` with `NO-CARRIER` (no cable) while Wi-Fi does the work. That makes "waiting for network" the strongest suspect. `systemd-analyze blame | head -n 5` will confirm it if `systemd-networkd-wait-online.service` is at the top.

Confirmed: `systemd-networkd-wait-online.service` is at the top of `blame`. Netplan tells it to wait for Ethernet, there's no cable, so it waits until it times out. Fix: mark `enp2s0` as `optional: true` in netplan (steps in [linux-commands.md](linux-commands.md), "Fix: boot delay from the unplugged Ethernet port").

Result: added `optional: true` under `enp2s0` in `/etc/netplan/00-installer-config.yaml`, applied it, rebooted. ~2 min → ~4 s.

Lesson: the slow boot wasn't old hardware or Linux being slow. It was one service waiting for a cable that isn't there. Measuring found it in two commands, and fixing it took one line.

---

## 3. If the old partitions are mounted read-only, can I still open the files?

Question: I mounted the old Windows partitions with `-o ro`. Does read-only mean I can't open them?

Answer: You can open them. Read-only blocks changes, not access. Think of a museum: you can look at everything, but you can't touch.

| Action | Allowed? |
|---|---|
| Browse folders, list files | Yes |
| Open and read files | Yes |
| Copy files from the disk to somewhere else | Yes, because copying only reads the original |
| Edit, rename, move, delete, create | No: `Read-only file system` error, even with `sudo` |

Try it:

```bash
cd /mnt/sda2
ls -lh
touch test.txt        # fails: Read-only file system
cd ~
```

Why use it here: those ~390 GB are probably the only copy of my old files. Read-only means a typo (`rm` in the wrong folder, say) can't destroy anything while I explore.

The catch on a server: there's no screen app for photos, videos or PDFs. On the Dell I can browse, check file types with `file`, read text files with `less`, and copy files. To actually view media, I copy it to the Acer, over SSH in Phase 2 or on a USB stick.

Commands are listed in [linux-commands.md](linux-commands.md), under Assignment 2, Step 7, "What read-only allows".

---

## 4. What is `du`?

Question: What does `du` do?

Answer: `du` = disk usage. It shows how much disk space files and folders take up.

It pairs with `df`:

- `df` (disk free): how full is the whole disk? Like checking how full your phone storage is.
- `du` (disk usage): which folders are filling it? Like opening the storage screen to see which apps are big.

Plain `du` with no options lists every subfolder, one per line, and floods the screen. Use it with options:

```bash
du -sh ~                                  # total size of my home folder
du -sh *                                  # size of each item in the current folder
du -h --max-depth=1 ~ | sort -h           # each folder in home, smallest to largest
sudo du -xh --max-depth=1 / | sort -h     # each top-level folder of the whole system
```

| Option | Meaning |
|---|---|
| `-h` | Human-readable (`K`, `M`, `G` instead of raw numbers) |
| `-s` | Summarize: one total per argument instead of every subfolder |
| `--max-depth=1` (or `-d 1`) | Go only one level deep |
| `-x` | Stay on one filesystem (skip `/proc`, `/sys`, other mounted disks) |
| `-a` | Include files too, not just folders |

Why `sudo` for `/`: some folders (like `/root`) can only be read by root. Without `sudo` you get `Permission denied` lines and the totals come out too small. To hide those errors instead, add `2>/dev/null`: `2` is the error output, and `/dev/null` is a black hole that throws away anything sent to it.

`du` vs `ls -lh`: `ls` shows how big the content of a file is. `du` shows how much disk space it actually takes. Disks store data in blocks (usually 4 KB), so a 3-byte file still uses 4.0K on disk.

```bash
echo hi > test.txt     # create a tiny file (3 bytes: "hi" + newline)
ls -lh test.txt        # shows 3
du -h test.txt         # shows 4.0K
rm test.txt            # clean up
```

---

## 5. What does `sudo ncdu -r /mnt/sda2` do?

Question: What is this command for?

Answer: It opens an interactive disk usage browser on the old Windows partition, in a mode where nothing can be deleted.

| Part | Meaning |
|---|---|
| `sudo` | Run as root, so every folder can be read and the totals are complete |
| `ncdu` | NCurses Disk Usage: `du` with a full-screen, browsable interface |
| `-r` | Read-only: turns off ncdu's built-in delete key (`d`) |
| `/mnt/sda2` | Where the old Windows partition is mounted |

Why `ncdu` instead of `du` here:

- `du` prints a list and exits. To look inside a big folder you run it again, and it rescans everything. On ~390 GB of slow laptop HDD, each scan takes minutes.
- `ncdu` scans once and shows progress while it works. Then you browse the results like a file manager: biggest items at the top, `Enter` to go into a folder, `←` to come back. No rescanning.

Why `-r`: ncdu can delete files (press `d`), which makes it a cleanup tool too. While exploring a disk that holds the only copy of old files, `-r` removes that risk. `/mnt/sda2` is already mounted read-only, so this is a second safety layer. That's a good habit with disks you care about.

- `-r` = no deleting
- `-rr` = no deleting, and no opening a shell from inside ncdu (`b` key) either

Keys:

| Key | Action |
|---|---|
| `↑` `↓` | Move |
| `Enter` / `→` | Open folder |
| `←` | Go back up |
| `i` | Info about the selected item |
| `s` / `n` | Sort by size / by name |
| `?` | Help |
| `q` | Quit |

Source: [ncdu manual](https://dev.yorhel.nl/ncdu/man)

---

## 6. ncdu shows my files but won't open them. If I close it, does it rescan?

Question: `sudo ncdu -r /mnt/sda2` finished and I can see all the files, but I can't open any. If I quit, will it scan everything again?

Answer: ncdu is a map of sizes, not a file opener. It only measures, so `Enter` goes into folders but does nothing on files.

Opening files without losing the scan:

1. In ncdu, go to the folder you want and press `b`. A shell opens inside that folder.
2. Look around: `ls -lh`, `file <name>` (what type it is), `less <name>` (read text, `q` to quit).
3. Type `exit` to go back to ncdu. The scan is still there.

Careful: ncdu ran with `sudo`, so that shell is a root shell (prompt ends in `#`). `/mnt/sda2` is read-only and safe, but the rest of the system isn't. Look, don't change, then `exit`.

If I quit with `q`:

- The results are gone, and running ncdu again rescans.
- The second scan is usually much faster. Linux keeps recently read folder information cached in RAM until a reboot or until the memory is needed.

Never rescan: save the scan to a file.

```bash
sudo ncdu -o ~/old-disk.json /mnt     # scan all three partitions once and save
ncdu -f ~/old-disk.json               # browse the saved results instantly, any time
```

- `-o` = output the scan to a file instead of browsing
- `-f` = read a saved scan from a file
- Works after a reboot or unmount too. It's a snapshot, which is fine for a read-only disk.

Reminder: photos, videos, PDFs and Word files can't be viewed on the server at all. Find them with ncdu, then copy them to the Acer (SSH in Phase 2, or a USB stick) to open them.

Source: [ncdu manual](https://dev.yorhel.nl/ncdu/man)

---

## 6. How do I zoom in / out?

Question: How do I make the text bigger or smaller?

Answer: Depends on which screen.

On the Dell's own screen (the text console): `Ctrl` + `+` doesn't work there. There's no app and no zoom, just the Linux kernel drawing text with a font. To make text bigger, switch to a bigger font.

Try it for now (resets on reboot):

```bash
ls /usr/share/consolefonts | grep 32x16     # list the big fonts available
setfont Lat15-TerminusBold32x16             # big, bold, easy to read
setfont Lat15-Terminus24x12                 # medium
setfont                                     # back to the default
```

- `/usr/share/consolefonts`: the folder where console fonts live.
- `32x16`: each character is 32 pixels tall and 16 wide. Bigger numbers = bigger text.
- If `setfont` complains about the console, put `sudo` in front.

Make it permanent:

```bash
sudo dpkg-reconfigure console-setup
```

A menu opens. Arrow keys to move, `Enter` to pick: `UTF-8` → `Guess optimal character set` → `TerminusBold` → `16x32` (biggest). It writes the choice to `/etc/default/console-setup`, so it survives reboots.

`dpkg-reconfigure` reruns the setup questions for a package that's already installed. Here, the package is `console-setup`, which controls the console's font and keyboard.

Over SSH from the Acer (Phase 2) or in Kiro: the text is drawn by the Windows app, so normal zoom works.

| Where | Zoom in | Zoom out | Reset |
|---|---|---|---|
| Windows Terminal / PowerShell | `Ctrl` + `=` or `Ctrl` + scroll up | `Ctrl` + `-` or `Ctrl` + scroll down | `Ctrl` + `0` |
| Kiro (whole UI) | `Ctrl` + `=` | `Ctrl` + `-` | `Ctrl` + `0` (numpad) |

---

## 7. Where does `sudo ncdu -o ~/old-disk.json /mnt` save the file?

Question: Where does this file end up?

Answer: In my home folder, on the SSD: `/home/atrocity/old-disk.json`.

| Part | Meaning |
|---|---|
| `~` | Shortcut for my home folder, `/home/atrocity`. Check with `echo ~`. |
| `~/old-disk.json` | A file called `old-disk.json` in my home folder |
| `/mnt` | What gets scanned (the three old partitions). Nothing is written there, and it's read-only anyway. |

What's inside: only the list of folders and files with their sizes. It's a map of the old disk, not a copy, so it's small (a few MB to tens of MB). Deleting it loses nothing.

Two details about `sudo`:

- `~` still means my home, not root's (`/root`). My shell replaces `~` with `/home/atrocity` before `sudo` even starts.
- The file is owned by root, because root created it. I can still read it, so `ncdu -f ~/old-disk.json` works without `sudo`.

```bash
echo ~                                   # /home/atrocity
ls -lh ~/old-disk.json                   # owner shows as root, plus the size
sudo chown atrocity: ~/old-disk.json     # make it mine (chown = change owner)
ls -lh ~/old-disk.json                   # owner now atrocity
```

`atrocity:` with a colon and nothing after it means "user atrocity, and that user's own group".

---

## 8. Are you about to format or delete the old disk?

Question: You asked whether I have somewhere to copy my files. Are you planning to format or delete the old disk?

Answer: No. Nothing is being formatted or deleted.

- Kiro can't run anything on the Dell. It only sees what I paste and edits these notes on the Acer. Every command on the Dell is one I type myself.
  - Update (Dec 10, Phase 2): no longer strictly true. The Acer's Dell key has no passphrase, so any program running as me on the Acer, Kiro included, could now log in with `ssh dell`. Kiro only does so when I ask. That's the trade-off of a key without a passphrase. Adding one (`ssh-keygen -p -f ~/.ssh/id_ed25519_dell`) closes it.
- So far everything has been read-only: `lsblk`, `df`, `smartctl`, and mounting with `-o ro`. Nothing on `sda` has changed.
- The "somewhere to copy" question was only about one of the options (B: copy off, then wipe). Keeping the disk exactly as it is (option A) is a perfectly good choice.

Decision for now: leave the old disk untouched. The SSD has 102 GB free, which is plenty until Phase 5. Then we decide whether the HDD becomes backup storage.

If I ever do choose to wipe it, it'll be a separate, deliberate step: first copy what I want to keep, then double-check the device name (`sda`, not `sdb`), and only then format.

---

## 9. How do I see the folder names on each old partition?

Question: How do I list what's on each old partition?

Answer: Use `ls` on each mount folder. First check the partitions are still mounted, because mounts don't survive a reboot.

```bash
findmnt /mnt/sda2                      # prints a line if mounted, nothing if not
ls /mnt/sda2 /mnt/sda3 /mnt/sda4       # top-level folders of all three, one block each
ls -lh /mnt/sda2                       # with sizes and dates
```

If they're not mounted (after a reboot):

```bash
sudo mount -t ntfs3 -o ro /dev/sda2 /mnt/sda2
sudo mount -t ntfs3 -o ro /dev/sda3 /mnt/sda3
sudo mount -t ntfs3 -o ro /dev/sda4 /mnt/sda4
```

Going deeper:

```bash
find /mnt/sda2 -maxdepth 2 -type d | less    # folders and their subfolders, 2 levels deep
ncdu -f ~/old-disk.json                      # the saved scan: folder names plus sizes
```

- `-maxdepth 2` = only go two levels down. `-type d` = directories only, no files.
- `| less` = scroll page by page. `q` to quit.
- `ncdu -f` is the nicest view if the scan was saved: biggest folders first, with sizes.

---

## 10. I opened my old files with `vi file.txt`. How do I list everything on the old disk?

Question: I recognise a lot of my old files and even opened some with `vi file.txt`. How do I get a full list of what's there?

Answer, part 1: vi on a read-only disk is safe. You can read, scroll and search, but `:w` (save) fails because the mount is read-only.

The one thing to remember in vi:

```text
Esc   then   :q!   then   Enter      -> quit without saving, from anywhere
```

vi starts in Normal mode, where keys are commands, not typing. `i` switches to Insert mode (typing). `Esc` goes back. `:` opens the command line at the bottom (`:q` quit, `:q!` force quit, `:wq` save and quit).

For just reading, `view file.txt` (vi in read-only mode) or `less file.txt` are safer habits. vi only shows text files properly. Word, PDF and photo files look like garbage in it.

Answer, part 2: make the list once, then search it instantly.

```bash
find /mnt/sda2 /mnt/sda3 /mnt/sda4 -type f > ~/old-disk-files.txt
wc -l ~/old-disk-files.txt
less ~/old-disk-files.txt
grep -i "photo" ~/old-disk-files.txt
```

| Part | Meaning |
|---|---|
| `find ... -type f` | List every file under those folders, with full paths |
| `> ~/old-disk-files.txt` | Save the output into a file in my home folder, instead of printing it |
| `wc -l` | Count lines, which here = number of files |
| `less` | Scroll the list |
| `grep -i "photo"` | Show only lines containing "photo", ignoring case |

Why save it: walking ~390 GB on a slow laptop HDD takes minutes, but searching a text file on the SSD takes a fraction of a second.

Folder overview instead of every file:

```bash
find /mnt/sda2 -maxdepth 2 -type d
sudo apt install tree
tree -d -L 2 /mnt/sda2
```

These lists contain personal file names. Keep them on the Dell, out of the public GitHub repo.

---

## 7. I can't scroll up on the Dell, long output is lost

Question: When a command prints a lot, the top part scrolls off the screen and I can't scroll back to it.

Answer: That's expected on the Linux text console. Old guides say `Shift` + `PageUp` scrolls back, but the Linux kernel removed that feature in version 5.9 (2020) because the code was buggy and nobody maintained it. Ubuntu 24.04 runs a much newer kernel, so there's no scrollback on the Dell's own screen. Check yours with `uname -r` (prints the kernel version).

The fix is to send long output somewhere you can move around in.

1. Pipe it into `less` (the everyday fix):

```bash
systemd-analyze blame | less
lsblk -f | less
sudo apt update 2>&1 | less     # 2>&1 = include error messages too
```

`less` is the same viewer `man` uses, so the keys are the same: `↑` `↓` or `Space` / `b` to scroll, `/word` to search, `n` next match, `g` / `G` top / bottom, `q` quit.

Why `2>&1`: commands have two outputs. `1` = normal output, `2` = errors and warnings. A pipe `|` only carries `1`. `2>&1` merges errors into normal output so `less` gets both.

2. Only need part of it?

```bash
command | head -n 20       # first 20 lines
command | tail -n 20       # last 20 lines
command | grep word        # only lines containing "word"
```

3. Save it to a file and read it as often as you like:

```bash
command > output.txt          # save (overwrites the file)
command | tee output.txt      # show on screen AND save
less output.txt
rm output.txt                 # clean up when done
```

`>` sends output into a file instead of the screen. `tee` splits it like a T-shaped pipe: one copy to the screen, one to the file.

4. Get scrollback back with `tmux`:

`tmux` runs your shell inside a window that keeps its own history. Check if it's installed with `which tmux` (if not: `sudo apt install tmux`).

```bash
tmux                # start it (green bar appears at the bottom)
```

Scroll: press `Ctrl` + `b`, let go, then press `[`. Now `PageUp` / `PageDown` / arrows scroll. `q` returns to typing. `exit` leaves tmux.

5. The real long-term fix: SSH (Phase 2). Once I log in to the Dell from the Acer, Windows Terminal handles scrolling, and I can copy-paste output instead of retyping it.

Source: [Phoronix: Linux 5.9 drops soft scrollback](https://www.phoronix.com/news/Linux-5.9-Drops-Soft-Scrollback)

---

## 11. What's the harm if my Wi-Fi MAC address leaks?

Question: The Dell's Wi-Fi MAC address was in my notes (inside the `altname` `wlx...`). What could someone do with it?

Answer: Very little. A MAC address is a hardware ID, not a password.

Where a MAC travels: only on the local network. Every router on the way to the internet swaps it for its own, so over IPv4 websites never see it. Nobody can reach or hack the Dell over the internet just by knowing it.

Correction (Phase 2, Lesson 3): IPv6 is the exception. `networkctl status wlp3s0` shows `IPv6 Address Generation Mode: eui64`, which builds the second half of the IPv6 address from the MAC. That address is public, so websites reached over IPv6 can see the MAC inside it. Check: `ip -6 addr show wlp3s0 scope global` has `ff:fe` in the middle. Fix: `ipv6-privacy: true` in netplan (Lesson 4).

The small, real risks:

| Risk | How likely / how bad |
|---|---|
| Linking the device to me | Wi-Fi sends MAC addresses unencrypted in every frame, even with WPA2, so anyone nearby with a sniffer already sees it. Publishing it next to my GitHub name lets someone match "that laptop" to "this person". Mild privacy issue. |
| Impersonating the Dell | Someone on my Wi-Fi could copy the MAC to grab its reserved IP or slip past a router MAC filter. They'd need my Wi-Fi password first, and then they could read the MAC out of the air anyway. |

Lesson: MAC filtering in a router isn't real security, because MACs are visible and easy to fake. The Wi-Fi password is what protects the network.

What's more sensitive: the router's MAC, called the BSSID. Wi-Fi location databases (Google, Apple, WiGLE) map router MACs to physical places, so a BSSID can reveal roughly where I live. Commands like `iw dev wlp3s0 link` print it on the `Connected to xx:xx:...` line. Hide that one before sharing output.

Why it was removed anyway: the notes already hid the MAC elsewhere, so the `wlx...` name was an accidental leak. The habit matters more than this one value: before posting output, check for passwords, network names, MAC addresses and public IPs.

---

## 12. What does "heartbeat.service: Consumed 1.485s CPU time over 17min wall clock time, 3.4M memory peak" mean?

Question: After my `heartbeat` service stopped, this line showed up. What is it telling me?

Answer: It's systemd's receipt for that run of the service. systemd keeps all of a service's processes in one cgroup (control group), counts what they use, and writes a summary to the journal when the service stops or crashes.

| Part | Meaning |
|---|---|
| `1.485s CPU time` | How long the CPU actually worked for this service, adding up the script and every `sleep` and `date` it started |
| `over 17min wall clock time` | How long the service was running in real time, like a clock on the wall. Here, since it last started. |
| `3.4M memory peak` | The most RAM it used at one moment, all of its processes together. 3.4 MB is tiny. |

CPU time vs wall clock time: the service existed for 17 minutes, but it was mostly asleep (`sleep 10`). The CPU only worked when it woke up to print a line.

```text
1.485 s ÷ (17 × 60 s) = 1.485 ÷ 1020 ≈ 0.15% of one CPU core
```

So the service is very light. Where the 1.485 s comes from: ~100 loops in 17 min (one every 10 s). Each loop starts two small programs (`date`, `sleep`), and starting a program costs a little CPU each time.

Why it matters later: when my Node.js API runs as a service, this line is a free health report.

- CPU time close to wall clock time = it was busy the whole time (heavy load, or stuck in a loop).
- Memory peak growing run after run = possible memory leak.

While the service is running, `systemctl status <service>` shows the same numbers live (`Memory:` and `CPU:` lines).

```bash
journalctl -u heartbeat | grep Consumed     # one receipt per run (each stop or crash)
journalctl -u heartbeat -n 5                # the lines around it: why it stopped
```

---

## 13. `touch api/server.js`: "No such file or directory"

Question: `touch api/server.js` fails with `No such file or directory`. Isn't `touch` supposed to create the file?

Answer: `touch` creates files, but not folders. The error is about the `api/` part: there's no `api` folder where I'm standing, so there's nowhere to put `server.js`.

`api/server.js` is a relative path: it means "the `api` folder inside my current folder". So it only works when two things are true:

1. I'm in `~/practice` (check with `pwd`)
2. `~/practice/api` exists (check with `ls`)

Usual causes:

| Cause | How to spot it | Fix |
|---|---|---|
| Not in `~/practice` (skipped `cd`, or `cd` failed) | `pwd` shows `/home/atrocity` or something else | `cd ~/practice` |
| `mkdir` step skipped, or failed | `ls ~/practice` shows no `api` (or `~/practice` doesn't exist) | `mkdir -p ~/practice/{api,frontend,scripts}` |
| Spaces inside the braces: `{api, frontend, scripts}` | `ls ~/practice` shows `{api,`. `ls` in the folder I ran it from shows `frontend,` and `scripts}` | Retype with no spaces, then remove the junk folders with `rmdir` |

Why the spaces break it: the shell splits a command into words at every space, before anything else happens. `{api, frontend, scripts}` turns into three separate words: `{api,`, `frontend,` and `scripts}`. None of them is a complete `{...}`, so there's no brace expansion, and `mkdir` creates three folders with those odd names. `rmdir` is the safe way to remove them, because it refuses to delete anything that isn't empty. Quote the names (`rmdir '{api,'`) so the shell passes them as-is.

Relative vs absolute paths:

- Relative: `api/server.js`. Depends on where I am (`pwd`).
- Absolute: `~/practice/api/server.js` or `/home/atrocity/practice/api/server.js`. Works from anywhere.

`mkdir -p` can create missing parent folders. `touch` has no such option, so the folder has to exist first.

---

## 14. In `chmod u+x`, what does `u` stand for?

Question: I know `r`, `w`, `x` are read, write, execute. What is `u`?

Answer: `u` = user, meaning the file's owner. A symbolic `chmod` command has three parts: who, how, and what.

```text
chmod  u   +   x   file
       │   │   │
       │   │   └── what: r, w, x
       │   └────── how:  +, -, =
       └────────── who:  u, g, o, a
```

| Part | Letter | Full form | Meaning |
|---|---|---|---|
| Who | `u` | user | The owner of the file (first `rwx` set in `ls -l`) |
| | `g` | group | Members of the file's group (second set) |
| | `o` | others | Everyone else (third set) |
| | `a` | all | `u` + `g` + `o` together. Leaving out who usually means all too: `chmod +x file`. |
| How | `+` | add | Add these permissions, keep the rest |
| | `-` | remove | Take these away, keep the rest |
| | `=` | set exactly | Replace that set with exactly these. `o=` = nothing for others. |
| What | `r` | read | Read a file / list a folder's names |
| | `w` | write | Change a file / create, delete, rename in a folder |
| | `x` | execute | Run a file / enter a folder |

Common trap: `o` is others, not owner. The owner is `u`. So `chmod o-r` removes read from everyone else, not from me.

How it lines up with `ls -l`:

```text
-  rwx   r-x   r--
   u     g     o
```

Examples:

```bash
chmod u+x script.sh       # owner may run it
chmod g+w notes.txt       # group may edit it
chmod o-rwx secret.txt    # others get nothing
chmod go-rwx secret.txt   # group and others get nothing (same as 600 on a rw- file)
chmod a+r readme.txt      # everyone may read it
chmod u=rw,go=r file      # exactly rw-r--r-- (= 644)
chmod u+rwx,g+rx,o= dir   # comma = several changes at once
```

Symbolic vs numbers: `chmod u+x` changes one thing and leaves the rest alone. `chmod 755` sets everything at once. Use symbols for small tweaks, numbers when I know exactly what I want.

Later letters in the same spot: `s` (setuid/setgid) and `t` (sticky) in Part 4, for example `chmod g+s dir` or `chmod +t dir`.

Source: `man chmod`, section "SYMBOLIC MODES".

---

## 15. What is `stat`?

Question: What does `stat` do?

Answer: `stat` = status. It shows everything the filesystem stores about a file: type, size, permissions, owner, and timestamps. That information is called metadata ("data about the data"). `ls -l` shows a short summary of it. `stat` shows all of it.

Example (`stat api/.env` after `chmod 600`):

```text
  File: api/.env
  Size: 0               Blocks: 0          IO Block: 4096   regular empty file
Device: 252,0   Inode: 1311234     Links: 1
Access: (0600/-rw-------)  Uid: ( 1000/atrocity)   Gid: ( 1000/atrocity)
Access: 2026-11-24 19:05:11.000000000 +0530
Modify: 2026-11-24 19:05:11.000000000 +0530
Change: 2026-11-24 19:12:40.000000000 +0530
 Birth: 2026-11-24 19:05:11.000000000 +0530
```

| Line | Meaning |
|---|---|
| `Size` | Content size in bytes (same as `ls -l`) |
| `Blocks` / `IO Block` | Disk space actually used. `Blocks` counts 512-byte units, `IO Block` is the block size (4096 = 4 KB). Why a tiny file uses 4.0K in `du` (doubt #4). |
| `regular empty file` | File type: `regular file`, `directory`, `symbolic link`... |
| `Inode` | The file's ID number on the disk. The name is just a label pointing to it. |
| `Links` | How many names point to that inode (hard links). Usually 1 for a file. |
| `Access: (0600/-rw-------)` | Permissions as a number and as letters. The leading `0` is for special bits (setuid, setgid, sticky). Part 4's `chmod 2775` shows up here as `2775`. |
| `Uid` / `Gid` | Owner and group, with their ID numbers. `1000` = the first user created on the machine. |
| `Access` (time) | Last read. Ubuntu doesn't update this on every read (`relatime`, to save disk writes), so `cat` may not change it. |
| `Modify` | Content last changed. This is the date `ls -l` shows. |
| `Change` | Metadata last changed: permissions, owner, name. Content changes update it too. |
| `Birth` | When the file was created |

Modify vs Change: `chmod 600` changed the permissions but not the content. So `Change` moved and `Modify` didn't.

Picking only some fields with `-c` (format), handy in scripts:

```bash
stat -c '%a %A %U %n' api/.env      # 600 -rw------- atrocity api/.env
```

`%a` = permissions as a number, `%A` = as letters, `%U` = owner name, `%n` = file name.

Seen before: the error `cp: cannot stat '...': No such file or directory`. `cp` runs a stat lookup on the source file first. "cannot stat" means the file wasn't found.

---

## 16. My umask is `0002`. What if it were `0001` or any other number?

Question: `umask` printed `0002`. What would `0001`, or any other value, do?

Answer: umask lists the permission bits to remove from every new file and folder. Each digit removes bits from one set, using the same numbers as `chmod`: `4` = r, `2` = w, `1` = x.

```text
umask  0     0     0     2
       │     │     │     └── others: remove w
       │     │     └──────── group:  remove nothing
       │     └────────────── user:   remove nothing
       └──────────────────── special bits (setuid/setgid/sticky): practically always 0
```

Starting points:
- New files start at `666` (`rw-rw-rw-`). No `x`, so a new or downloaded file never becomes runnable by accident. That's why `hello.sh` needed `chmod u+x`.
- New folders start at `777` (`rwxrwxrwx`). Folders need `x` to be entered.
- Strictly, the program creating the file asks for a mode (usually `666` / `777`), and the kernel removes the umask bits from it.

It's removal, not subtraction. Each digit says which bits to switch off, and a bit that isn't there stays off:

| umask digit | Removes | File (starts `6` = `rw-`) | Folder (starts `7` = `rwx`) |
|---|---|---|---|
| `0` | nothing | `6` `rw-` | `7` `rwx` |
| `1` | x | `6` `rw-` (had no x anyway) | `6` `rw-` |
| `2` | w | `4` `r--` | `5` `r-x` |
| `3` | w + x | `4` `r--` | `4` `r--` |
| `4` | r | `2` `-w-` | `3` `-wx` |
| `5` | r + x | `2` `-w-` | `2` `-w-` |
| `6` | r + w | `0` `---` | `1` `--x` |
| `7` | everything | `0` `---` | `0` `---` |

Example of why it isn't subtraction: umask `0007` on a file. `666 - 007` doesn't work (`6 - 7` is negative). Removing all bits from the others digit gives `660`.

Common umasks:

| umask | New files | New folders | When it's used |
|---|---|---|---|
| `0000` | `666` `rw-rw-rw-` | `777` `rwxrwxrwx` | Never on purpose: everyone can change everything |
| `0001` | `666` `rw-rw-rw-` | `776` `rwxrwxrw-` | Never: others can edit every file, and the folders are odd (others can write but not enter) |
| `0002` | `664` `rw-rw-r--` | `775` `rwxrwxr-x` | Mine. Good for teamwork in a shared group. |
| `0007` | `660` `rw-rw----` | `770` `rwxrwx---` | Team work, outsiders get nothing |
| `0022` | `644` `rw-r--r--` | `755` `rwxr-xr-x` | The classic default: root, most services |
| `0027` | `640` `rw-r-----` | `750` `rwxr-x---` | Stricter servers |
| `0077` | `600` `rw-------` | `700` `rwx------` | Fully private: only the owner |
| `0777` | `000` `---------` | `000` `---------` | Useless: even the owner is locked out (root still gets in) |

So `0001` would be a bad setting: it leaves every new file writable by every user on the machine.

Why mine is `0002`:

```bash
grep -E "^UMASK|^USERGROUPS_ENAB" /etc/login.defs
```

Ubuntu sets `UMASK 022` there. With `USERGROUPS_ENAB yes`, a user whose primary group is their own private group (user `atrocity`, group `atrocity`) gets the group digit relaxed to match the owner's: `022` becomes `002`. It's safe because my private group has only me in it.

Try it (affects only the current shell, back to normal at the next login):

```bash
cd ~/practice
umask 0077
touch private.txt
mkdir private-dir
ls -ld private.txt private-dir     # -rw------- and drwx------
umask 0022
touch classic.txt
mkdir classic-dir
ls -ld classic.txt classic-dir     # -rw-r--r-- and drwxr-xr-x
umask 0002                         # back to my default
umask -S                           # same thing in letters: u=rwx,g=rwx,o=rx (what's allowed)
```

Rules to remember:
- umask only affects new files. Existing files keep their permissions, and `chmod` can always change them afterwards.
- Permanent for me: a line like `umask 027` in `~/.bashrc`. For a service: `UMask=0002` in its systemd unit (Part 4 and Phase 3).

---

## 17. Can I SSH into the Dell from my office Wi-Fi if it's on?

Question: If the Dell is on at home, can I SSH into it from the office?

Answer: Not with the current setup. `ssh atrocity@192.168.1.11` only works on the home Wi-Fi. Being switched on isn't enough: the problem is reaching it.

Why it fails from the office:

- `192.168.1.11` is a private address. Every home and office reuses the `192.168.x.x` and `10.x.x.x` ranges. From the office, `192.168.1.11` means some office device, or nothing at all.
- The home router faces the internet with one public IP, shared by every device in the house. Think of an apartment building: the public IP is the street address, the private IPs are flat numbers. From outside you only reach the front door.
- The router blocks incoming connections by default. That's NAT (Network Address Translation) doing its job. It's also why the Dell is safe right now with password login still on.

Ways in:

| Option | How it works | Verdict |
|---|---|---|
| Tailscale (mesh VPN) | Dell and Acer both install it and join my private network ("tailnet"). Each device connects outward to Tailscale, so no router changes are needed. Then `ssh atrocity@<dell-tailscale-ip>`. | Best choice. Not exposed to the internet, works behind CGNAT, free for personal use. |
| Port forwarding | Tell the router: send port 22 traffic to `192.168.1.11`. | Puts SSH on the public internet: bots start guessing passwords within minutes. The public IP can also change. Often impossible anyway (see CGNAT). |

CGNAT (Carrier-Grade NAT): many ISPs (Jio, Airtel and others) don't give each home its own public IP. Many customers share one, so the router itself is behind another NAT run by the ISP. Port forwarding can't work then, because I don't control the ISP's NAT. Tailscale still works, since it only makes outgoing connections.

Office side:

- Office networks often block outgoing SSH (port 22). Tailscale usually gets through anyway, because it can fall back to relays over HTTPS (port 443).
- Company policy: check before connecting from a work laptop or the office network to a personal server, and before installing VPN software on a work machine. A personal laptop is the safer choice.

Before it can work at all:

1. SSH keys, and password login turned off (Phase 2, Lesson 2). Do this before the Dell is reachable from anywhere but home.
2. The Dell stays awake with the lid closed (Phase 2, Lesson 3). Right now closing the lid suspends it, and a sleeping server can't answer.
3. Then add Tailscale (Phase 2, Lesson 7).

A fixed LAN IP doesn't matter for Tailscale: it gives each device its own stable address (`100.x.y.z`) and a name.

Check for CGNAT (Dell, at home):

```bash
curl -4 ifconfig.me      # the public IPv4 the internet sees for my home
```

`curl` fetches a web page and prints it. `ifconfig.me` replies with the IP my request came from. `-4` = IPv4 only. Compare it with the WAN / Internet IP on the router's admin page (usually `http://192.168.1.1`). Different, or the router's starts with `100.64`–`100.127` = CGNAT. Don't write either IP in these notes: the repo is public.

---

## 18. I typed a passphrase in `ssh-keygen` by mistake. What is it, and can I delete it?

Question: Making the Dell key (`ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_dell -C "acer-to-dell"`), I typed something at the passphrase prompt without meaning to. What is it, and can I remove it?

Answer: It's the key's passphrase, a password that encrypts the private key file. Nothing broke: the key pair was created (Dec 3, 02:03), the old `id_ed25519` is untouched, and Step 1 asks for a passphrase anyway.

- It stays on the Acer. The Dell never sees it, and it has nothing to do with the Dell password.
- It protects the key file. Without it, anyone who gets a copy of `id_ed25519_dell` (malware, a leaked backup) can log in to the Dell as me.
- The cost is typing it when the key is used. Step 4 (ssh-agent) brings that down to once: the Windows agent keeps the unlocked key across reboots.

Can I delete it: yes, if I know what I typed. `-p` changes it, and an empty new passphrase removes it:

```powershell
ssh-keygen -p -f $env:USERPROFILE\.ssh\id_ed25519_dell
```

```text
Enter old passphrase:                              <- what I typed by mistake
Key has comment 'acer-to-dell'
Enter new passphrase (empty for no passphrase):    <- Enter = none
Enter same passphrase again:                       <- Enter again
Your identification has been saved with the new passphrase.
```

Only the lock on the file changes. The key inside stays the same, so the `.pub` still matches.

First, check whether I remember it:

```powershell
ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519_dell
```

`-y` prints the public key, worked out from the private key. To read the private key it has to unlock it, so it asks for the passphrase. Nothing shows while typing.

| Result | Meaning | Next |
|---|---|---|
| `ssh-ed25519 AAAA... acer-to-dell` | I remember it | Keep it and go to Step 2 (recommended), or remove it with `-p` |
| `incorrect passphrase supplied to decrypt private key` | Wrong, or a typo | Try again. Still wrong: make a new key |

Forgotten passphrase: it can't be recovered or reset, because no copy of it exists anywhere. That's what makes it useful. Make the key again: `↑` to get the Step 1 command back, run it, and answer `y` to `Overwrite (y/n)?`. That's the one exception to "answer `n`": the prompt names `id_ed25519_dell`, which is brand new and not on the Dell yet. Any other name, answer `n`.

---

## 19. Why use PowerShell when I have Git Bash?

Question: The steps use PowerShell, but I already have Git Bash. Can I use that instead?

Answer: Yes, and for this course Git Bash is the better fit. It speaks the same language as the Dell, so there's no `$env:USERPROFILE` / `%USERPROFILE%` confusion: `~`, `ls`, `cat`, `nano`, `chmod` all work the same on both machines.

The Acer has two separate SSH programs (checked Dec 8):

| | Git Bash | Windows (PowerShell, cmd) |
|---|---|---|
| Program | `/usr/bin/ssh`, OpenSSH 10.5p1 | `C:\Windows\System32\OpenSSH\ssh.exe`, OpenSSH for Windows 9.5p2 |
| Home folder | `~` = `/c/Users/ACER` | `C:\Users\ACER` |
| Key files, `known_hosts`, `config` | Same folder: `C:\Users\ACER\.ssh` | Same folder |
| Extras | `ssh-copy-id`, `nano`, `scp`, `ssh-agent` | `scp`, `ssh-agent` (a Windows service) |
| ssh-agent | A normal program, started per window, gone when the window closes unless set up in `~/.bashrc` | A Windows service, keeps keys across reboots |
| Used by | Me, in Git Bash | VS Code/Kiro Remote-SSH, Windows apps |

So the keys, the trusted hosts and the `ssh dell` shortcut are shared. Only the agent differs: a key added to the Windows agent isn't visible to Git Bash's `ssh`, and the other way round.

Choice for this course: Git Bash for everyday `ssh`, `scp` and `ssh-copy-id`. Set up the Windows agent later only if an editor's Remote-SSH needs it.

Git Bash quirks to know:
- `/c/Users/ACER` is Git Bash's way of writing `C:\Users\ACER`. Both refer to the same folder.
- Paths with backslashes need quotes in Git Bash (`"C:\Users\ACER"`), or use forward slashes (`C:/Users/ACER`).
- Commands on the Acer still act on the Acer. Git Bash only looks like Linux.

---

## 20. `ssh atrocity@192.168.1.11` times out. How do I find the Dell's IP?

Question: SSH to `192.168.1.11` times out. How do I find out what the Dell's IP is now?

Answer: The Dell's IP changed. It was back at `192.168.1.8`.

The router hands out IPs with DHCP, like a hotel giving out room keys. The lease runs out after about a day. If the Dell was off or asleep when that happened, the router could give `.11` to another device and hand the Dell a different address when it came back. Timed out = nothing answered at the old address.

How Kiro could find it without touching the Dell: Kiro runs on the Acer, and the Acer is on the same Wi-Fi. So it can ask the network from the Acer. The clue was the Dell's MAC prefix `10:5b:ad`, recorded in these notes from `ip addr` back in Assignment 1.

How it was found, from the Acer:

1. `ipconfig`: the Acer was at `192.168.1.4`, so it was on the home Wi-Fi. (At the office it would be on a different network, see doubt #17.)
2. `ping 192.168.1.11`: `Request timed out`.
3. Ping sweep, then `arp -a`: ping every address `192.168.1.1`–`254` once, so every device answers and lands in the Acer's ARP table. The entry with the Dell's MAC prefix `10-5b-ad` was at `192.168.1.8`.
4. `ping 192.168.1.8` answered with `TTL=64`. Linux starts packets at TTL 64, Windows at 128, so it's a Linux machine.
5. Port 22 at `.8` greeted with `SSH-2.0-OpenSSH_10.2p1 Ubuntu`. That's the Dell's SSH server.

Why the MAC and not the IP: the IP is borrowed from the router and can change. The MAC is burned into the Wi-Fi card and stays the same. It's the reliable way to recognise a device on the LAN.

Other ways to find it:

- On the Dell's own screen: `hostname -I`.
- The router's admin page (`http://192.168.1.1`): a list of connected devices with names, IPs and MACs.

After finding it:

- Update `HostName` in `~/.ssh/config`, or `ssh dell` keeps going to the old address.
- The first login to the new address asks to confirm the fingerprint again. `known_hosts` stores keys by address, and `.8` isn't in it yet. Same fingerprint (`SHA256:uKb8...rXWE`) = same Dell.

Stop it from happening again: a DHCP reservation in the router tells it "always give this MAC the same IP" (Phase 2, Lesson 3). It's moved twice now, so that's next.

Commands are in [linux-commands.md](linux-commands.md), Phase 2, Lesson 1, "Finding the Dell's IP when SSH times out".

---

## 21. Is `192.168.1.8` the router's IP or my Wi-Fi IP?

Question: Is `192.168.1.8` the router's address, or the Wi-Fi's?

Answer: Neither. It's the Dell's own address on the home Wi-Fi network. The Wi-Fi network doesn't have one IP: every device on it gets its own, and the router hands them out.

| Address | Whose | Changes? |
|---|---|---|
| `192.168.1.0/24` | The home Wi-Fi network itself: every address from `192.168.1.1` to `192.168.1.254` | No |
| `192.168.1.1` | The router (gateway). Its admin page is `http://192.168.1.1`. | No |
| `192.168.1.4` | The Acer | Can (DHCP) |
| `192.168.1.8` | The Dell, on its Wi-Fi card `wlp3s0` | Can (DHCP): it was `.11` before |
| Public IP | The router's address on the internet, from the ISP. Shared by every device at home. (`curl -4 ifconfig.me`, doubt #17) | Can, and is never written in these notes |

Analogy: the Wi-Fi network is an apartment building, `192.168.1.1` is the reception desk (the router), and `.4` and `.8` are flat numbers. The public IP is the building's street address.

Seeing it on each machine:

- Dell: `ip route` shows `default via 192.168.1.1` (the router) and `src 192.168.1.8` (the Dell itself).
- Acer: `ipconfig` shows `IPv4 Address 192.168.1.4` (the Acer itself) and `Default Gateway 192.168.1.1` (the router).

---

## 22. What is `dig`?

Question: What does `dig` do? (Typed as "digf" at first. Typing `digf` on the Dell gives `Command 'digf' not found`, and Ubuntu usually suggests `dig`.)

Answer: `dig` = Domain Information Groper. It asks DNS a question and prints the full answer, so I can see exactly what DNS said.

DNS (Domain Name System) is the internet's phone book: it turns a name like `google.com` into an IP address. Computers connect to IPs, people remember names. Every `ping google.com`, `curl` or `apt update` does a DNS lookup first.

```bash
dig google.com
```

Main parts of the output:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41234
;; QUESTION SECTION:
;google.com.                    IN      A
;; ANSWER SECTION:
google.com.             300     IN      A       142.250.x.x
;; Query time: 21 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
```

| Part | Meaning |
|---|---|
| `status: NOERROR` | The lookup worked. `NXDOMAIN` = that name doesn't exist (typo, or a dead domain). `SERVFAIL` = the DNS server had a problem. |
| `QUESTION` | What I asked: the `A` record (IPv4 address) for `google.com.` |
| `ANSWER` | The reply: name, TTL, class, type, value |
| `300` (TTL) | Time To Live: how many seconds this answer may be cached before asking again |
| `A` | Record type. `A` = IPv4, `AAAA` = IPv6, `MX` = mail servers, `NS` = the servers in charge of the domain |
| `Query time` | How long the answer took. Run it twice: the second one is much faster, because it comes from the cache. |
| `SERVER` | Who answered. `127.0.0.53` = Ubuntu's local resolver (`systemd-resolved`), which forwards to the router or ISP. |

`dig` vs the other lookup commands:

| Command | Checks `/etc/hosts`? | Use it for |
|---|---|---|
| `getent hosts google.com` | Yes, first | "What will my programs actually connect to?" |
| `resolvectl query google.com` | Yes | Asking Ubuntu's resolver, with a short summary |
| `dig google.com` | No: talks to DNS directly | Debugging DNS itself: TTLs, record types, which server answered |

So if a name is overridden in `/etc/hosts`, `getent` and `dig` can disagree. That's a useful clue when "it works in dig but not in my app".

Handy forms:

```bash
dig +short google.com          # only the IP, no extra text
dig +short google.com AAAA     # IPv6 instead
dig @1.1.1.1 google.com        # skip my resolver and router, ask Cloudflare directly
```

`dig @1.1.1.1` answers "is my DNS broken, or the domain?". If the normal `dig` fails but `@1.1.1.1` works, the problem is my resolver or router.

Missing? `sudo apt install bind9-dnsutils`. On Windows, the closest built-in tool is `nslookup google.com`.
