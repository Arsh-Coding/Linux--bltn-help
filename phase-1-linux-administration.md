# Phase 1 Study Guide: Linux Administration

Goal of Phase 1: operate Ubuntu Server comfortably from the command line, with no graphical interface.

| | |
|---|---|
| Server | Dell laptop: Intel i5-8250U (4 cores / 8 threads), 8 GB RAM, 128 GB SSD + 1 TB HDD |
| OS | Ubuntu Server 26.04.1 LTS |
| Managed from | Acer laptop (Windows) |
| Completed | Nov 29, 2026 |

Companion files:
- [linux-commands.md](linux-commands.md): the running notebook. Every command as I learned it, my real outputs, and the troubleshooting log.
- [linux-doubts.md](linux-doubts.md): questions I asked along the way, with answers.

How each chapter works: definitions first, then the commands, then a worked example from my own Dell, then the mistakes to avoid.

## Contents

1. [Core ideas and vocabulary](#1-core-ideas-and-vocabulary)
2. [Working in the terminal](#2-working-in-the-terminal)
3. [Getting to know the machine](#3-getting-to-know-the-machine)
4. [The filesystem layout](#4-the-filesystem-layout)
5. [Working with files and folders](#5-working-with-files-and-folders)
6. [Reading and editing text](#6-reading-and-editing-text)
7. [Storage](#7-storage)
8. [Permissions](#8-permissions)
9. [Users, groups and sudo](#9-users-groups-and-sudo)
10. [Packages](#10-packages)
11. [Processes and services](#11-processes-and-services)
12. [Logs and troubleshooting](#12-logs-and-troubleshooting)
13. [Self-test](#13-self-test)
14. [What changed on the Dell](#14-what-changed-on-the-dell)
15. [Quick reference](#15-quick-reference)

---

## 1. Core ideas and vocabulary

| Term | Definition |
|---|---|
| Operating system (OS) | The software that manages the hardware and lets programs run on it. |
| Kernel | The core of the OS. It talks to the hardware (CPU, memory, disks, network), runs processes, and enforces permissions. Strictly, "Linux" is the name of this kernel. Check the version with `uname -r`. |
| Distribution (distro) | The kernel plus tools, a package manager and default settings, shipped together. Ubuntu, Debian and Fedora are distributions. |
| Ubuntu Server | Ubuntu without a desktop. Text only, built to run services. |
| LTS | Long Term Support. Ubuntu publishes an LTS release every two years (April of even years) with 5 years of free security updates. 26.04 is supported until 2031, longer with Ubuntu Pro. |
| Shell | The program that reads my commands and runs them. Ubuntu's default shell is bash. |
| Terminal | The screen or window where the shell runs. |
| Console | The machine's own screen and keyboard. |
| TTY | Linux's name for a terminal device. `tty1`–`tty6` are the console's virtual terminals (`Ctrl + Alt + F1`…`F6`). `pts/0`, `pts/1`… are pseudo-terminals, used by SSH sessions. |
| Command, option, argument | In `ls -l /etc`: `ls` is the command, `-l` is an option (changes how it behaves), `/etc` is the argument (what it acts on). |
| root | The superuser, user ID 0. Can do anything, and permission checks don't apply to it. |
| sudo | Runs one command as root, after I prove who I am with my own password. Every use is logged. |
| Process | A running program. Each has a number, its PID (process ID). |
| Daemon | A background process with no terminal. Names often end in `d`: `sshd`, `journald`. |
| Service | A daemon managed by systemd. |
| systemd | The first process (PID 1). It starts the system, manages services and collects logs. |
| Package | An archive (`.deb` on Ubuntu) holding a program's files plus metadata: version, dependencies, install scripts. |
| Repository | A server that hosts packages. `apt` downloads from Ubuntu's repositories. |
| Filesystem | Two meanings: the whole folder tree starting at `/`, or the format on a partition (`ext4`, `ntfs`). |
| Mount | Attach a filesystem to a folder in the tree, so its files appear there. |
| Permissions | Rules that say who may read, write or execute a file. |

Two ideas that explain a lot of Linux:
- Everything is a file. Disks (`/dev/sda`), kernel information (`/proc`, `/sys`) and settings (`/etc`) all appear as files.
- Settings are plain text. Almost all configuration lives in text files, so reading and editing text (`cat`, `grep`, `nano`) is the core admin skill.

---

## 2. Working in the terminal

### The prompt

```text
atrocity@atrocity-old-dell:~$
   |            |         | |
   |            |         | +-- $ = normal user, # = root
   |            |         +---- current folder (~ = home, /home/atrocity)
   |            +-------------- hostname (this machine's name)
   +--------------------------- username
```

### Options

- Short options: one dash and one letter. `-l`, `-a`. They can be combined: `ls -la` = `ls -l -a`.
- Long options: two dashes and a word. `--since`, `--no-pager`.
- Some options take a value: `-n 20`, `--since "1 hour ago"`.
- Options are case-sensitive. `df -T` (add a Type column) and `df -t` (filter by type, needs a value) are different options.

Mistakes I made, all from one missing or extra character: `df -ht`, `cut -d: f1`, `journalctl ----since`.

### Keys worth knowing

| Key | What it does |
|---|---|
| `Tab` | Complete a command, file name or package name. Press twice to list the options. Prevents typos. |
| `↑` / `↓` | Previous / next command from history |
| `Ctrl + R` | Search the command history: type part of an old command, `Enter` to run it |
| `Ctrl + C` | Stop the running command |
| `Ctrl + D` | End of input. At an empty prompt, logs out. |
| `Ctrl + L` | Clear the screen (same as `clear`) |
| `q` | Quit full-screen viewers: `less`, `man`, `top`, `systemctl status` |

### Getting help

| Command | Use |
|---|---|
| `<command> --help` | Short summary, printed straight to the screen |
| `man <command>` | The full manual |
| `man -k <word>` | Search all manuals by keyword |
| `man 5 fstab` | A specific manual section. `1` = commands, `5` = file formats, `7` = overviews (`man 7 hier`), `8` = admin commands. |

Inside `man` and `less`: `Space` next page, `b` back, `/word` search, `n` next match, `g` / `G` top / bottom, `q` quit.

### Streams, pipes and redirection

Every program has three streams:

| Number | Name | Default |
|---|---|---|
| 0 | stdin (standard input) | The keyboard |
| 1 | stdout (standard output) | The screen |
| 2 | stderr (standard error) | The screen |

| Syntax | Meaning | Example |
|---|---|---|
| `a \| b` | Pipe: a's output becomes b's input | `ls /etc \| wc -l` |
| `> file` | Write output to a file (overwrites it) | `find /mnt -type f > ~/old-disk-files.txt` |
| `>> file` | Append to the end of a file | `echo 'line' >> script.sh` |
| `2> file` | Write errors to a file | `du -sh /* 2> errors.txt` |
| `2>/dev/null` | Throw errors away. `/dev/null` discards everything written to it. | `apt list --installed 2>/dev/null` |
| `2>&1` | Send errors to the same place as normal output | `command 2>&1 \| less` |
| `\| tee file` | Show on screen and save to a file | `systemctl --failed \| tee failed.txt` |
| `$(command)` | Run a command and insert its output | `upower -i $(upower -e \| grep BAT)` |

`sudo` and `>`: in `sudo echo x > /etc/file`, the `>` is handled by my own shell, which isn't root, so it fails. Use `echo x | sudo tee /etc/file` instead: `tee` runs as root and writes the file.

### Quoting and wildcards

| Syntax | Meaning |
|---|---|
| `'single quotes'` | Everything literal. Nothing inside is expanded. Use for text containing `!`, `$` or `*`. |
| `"double quotes"` | Keeps spaces together, but `$variables` and `$(commands)` are still expanded |
| `*` | Any characters. `*.yaml` = every name ending in `.yaml`. |
| `?` | Exactly one character |
| `{a,b,c}` | Brace expansion: `mkdir {api,scripts}` = `mkdir api scripts` |

The shell expands wildcards before the command runs. The command only ever sees the finished list of names.

### Chaining commands and exit codes

Every command ends with an exit code: `0` = success, anything else = failure. `echo $?` prints the last one.

| Syntax | Meaning |
|---|---|
| `a ; b` | Run a, then b, whatever happened |
| `a && b` | Run b only if a succeeded |
| `a \|\| b` | Run b only if a failed |

### Limits of the Dell's console

The text console has no scrollback (removed from the kernel in 5.9) and no zoom.
- Long output: `| less`, `| head -n 20`, `| tail -n 20`, `| grep word`.
- Keep a record: `| tee file`, or `script ~/session.log` to record everything until `exit`.
- Scrollback: `tmux` (`Ctrl + b`, then `[`).
- Bigger text: `setfont Lat15-TerminusBold32x16`.
- The real fix: SSH from the Acer (Phase 2).

---

## 3. Getting to know the machine

| Command | Answers | What to look for |
|---|---|---|
| `cat /etc/os-release` | Which OS and version? | `PRETTY_NAME`, `VERSION` |
| `uname -r` | Which kernel? | Version number |
| `lscpu` | Which CPU? | `Model name`, `CPU(s)`, `Thread(s) per core`, `Virtualization` |
| `free -h` | How much RAM? | `total` and `available` (not `free`) |
| `lsblk` | Which disks and partitions? | `NAME`, `SIZE`, `TYPE`, `MOUNTPOINTS` |
| `df -h` | How full is each filesystem? | `Use%` |
| `ip addr` | Network interfaces and IP addresses | `inet 192.168...`, `state UP` |
| `hostname -I` | Just the IP addresses | |
| `top` / `htop` | Live CPU, memory and processes | `load average`, `%Cpu id`, `avail Mem` |
| `upower -b` | Battery state and health | `state`, `percentage`, `capacity` |
| `systemctl --type=service --state=running` | Which services are running? | |

Reading the numbers:
- RAM: Linux uses spare memory as a disk cache (`buff/cache`) and gives it back when programs need it. `available` is the real "how much can I still use". `free` is misleadingly small.
- Load average: the average number of processes wanting the CPU over the last 1, 5 and 15 minutes. Compare it with the thread count: 8.0 on my 8-thread CPU = fully busy.
- `%Cpu(s)`: `us` = programs, `sy` = kernel, `id` = idle, `wa` = waiting for the disk (high `wa` = the disk is the bottleneck).
- Swap: disk space used as emergency memory. Swap in use = RAM is running short.

My Dell:

| Item | Value |
|---|---|
| OS | Ubuntu 26.04.1 LTS "Resolute Raccoon" |
| CPU | Intel Core i5-8250U, 4 cores / 8 threads, VT-x virtualization |
| RAM | 7.1 GiB usable, ~0.6 GB used at idle, 4 GiB swap |
| SSD (`sdb`) | 128 GB, holds Ubuntu |
| HDD (`sda`) | 1 TB laptop disk, old Windows data partitions |
| Network | Wi-Fi `wlp3s0` (Qualcomm Atheros, driver `ath10k_pci`), Ethernet `enp2s0` unused |
| Battery | 64% of original capacity, charge limit 75–80%, ~5 W at idle |

RAM (8 GB) is the real limit for later phases, not the CPU. The full roadmap (Node.js, Nginx, PostgreSQL, MongoDB, Redis, Docker, monitoring) fits in about 3–5 GB.

---

## 4. The filesystem layout

Linux has a single tree that starts at `/` (the root). There are no drive letters. Extra disks are mounted onto folders inside the tree. The layout follows a standard, the Filesystem Hierarchy Standard (FHS), so every Linux server looks alike.

| Folder | Holds |
|---|---|
| `/etc` | System-wide configuration, as text files |
| `/home` | One folder per user. `/home/atrocity` = `~` |
| `/root` | The root user's home |
| `/usr` | Installed programs (`/usr/bin`), libraries (`/usr/lib`), shared data (`/usr/share`) |
| `/usr/local` | Software installed by hand rather than by apt |
| `/opt` | Large third-party applications, each in its own folder |
| `/srv` | Data this machine serves: websites, project files |
| `/var` | Data that changes: logs (`/var/log`), caches, databases (`/var/lib`) |
| `/tmp` | Temporary files, wiped at every reboot (stored in RAM on this Ubuntu) |
| `/boot` | The kernel and boot loader |
| `/dev` | Devices shown as files: disks, terminals, `/dev/null` |
| `/proc`, `/sys` | Virtual: live information from the kernel, nothing stored on disk |
| `/run` | Runtime data in RAM, rebuilt at every boot |
| `/mnt`, `/media` | Mount points: disks mounted by hand / removable drives |
| `/bin`, `/sbin`, `/lib` | On modern Ubuntu, symlinks into `/usr` |

Paths:
- Absolute path: starts at `/` and works from anywhere. `/home/atrocity/practice`.
- Relative path: starts from the current folder. `practice/api`.
- `.` = this folder, `..` = the folder above, `~` = my home, `cd -` = back to the previous folder.

Where a server application lives by convention: code in `/srv/<app>` or `/opt/<app>`, settings in `/etc/<app>/`, data in `/var/lib/<app>/`, logs in the journal or `/var/log/<app>/`.

---

## 5. Working with files and folders

| Command | What it does |
|---|---|
| `pwd` | Print the current folder |
| `cd <dir>` | Change folder |
| `ls -la` | List everything, including hidden files, with details |
| `ls -ld <dir>` | Details of the folder itself, not its contents |
| `mkdir -p <dir>` | Create a folder, plus any missing parent folders |
| `touch <file>` | Create an empty file, or update an existing file's date |
| `cp <src> <dest>` | Copy. `-r` for folders. |
| `mv <src> <dest>` | Move or rename |
| `rm <file>` | Delete a file. There is no Recycle Bin. |
| `rm -r <dir>` | Delete a folder and everything in it |
| `rm -i` / `rm -ri` | Ask before each deletion |
| `rmdir <dir>` | Delete a folder only if it's empty |
| `ln -s <target> <link>` | Create a symbolic link (a shortcut) |
| `find <dir> -name "*.pdf"` | Search by name (`-iname` ignores case, `-type f` files only, `-type d` folders only, `-size +1G` big files) |
| `file <name>` | Identify a file's real type, whatever its extension says |

Definitions:
- Hidden file: a name starting with `.` (`.env`, `.bashrc`). Shown only with `ls -a`.
- Symbolic link (symlink): a small file that points to another path. `ls -l` shows it as `name -> target`. Examples on the Dell: `/bin -> usr/bin`, and the masked dracut file `-> /dev/null`.

Safe deleting:
1. Run `ls` with the exact same pattern first. Check the list. Then replace `ls` with `rm`.
2. Watch for stray spaces: `rm -rf ~ /practice` deletes the whole home folder.
3. Use `rm -ri` while learning, and `-f` (force) only when sure.
4. Never run `rm -rf` on `/`, `/etc`, `/usr` or `~` itself.

---

## 6. Reading and editing text

### Reading

| Command | Use |
|---|---|
| `cat <file>` | Print a whole file |
| `less <file>` | Page through a file (`q` quits) |
| `head -n 20` / `tail -n 20` | First / last 20 lines |
| `tail -f <file>` | Follow a growing file live |
| `wc -l` | Count lines |
| `grep <word> <file>` | Lines containing a word |
| `diff <old> <new>` | Only the lines that differ between two files |

`grep` options I use:

| Option | Meaning |
|---|---|
| `-i` | Ignore upper/lower case |
| `-v` | Invert: lines that don't match. `grep -v password` shows a config without the password line. |
| `-c` | Count matches instead of printing them |
| `-l` | Print only the names of files that match |
| `-x` | The whole line must match |
| `-E` | Extended patterns: `"aer\|ath10k"` = either word |
| `-A 3` / `-B 3` / `-C 3` | Also print 3 lines after / before / around each match |

### Editing with nano

| Key | Action |
|---|---|
| `Ctrl + O`, `Enter` | Save |
| `Ctrl + X` | Exit |
| `Ctrl + K` / `Ctrl + U` | Cut line / paste |
| `Ctrl + W` | Search |
| `Alt + U` | Undo |

### Surviving vi

vi starts in Normal mode, where keys are commands, not text. `i` enters Insert mode (typing), `Esc` returns to Normal mode. To quit without saving from anywhere: `Esc`, then `:q!`, then `Enter`. `:wq` saves and quits. `view <file>` opens a file read-only.

### The editing routine for any config file

1. Look: `cat` or `less` the file.
2. Back up: `sudo cp file file.bak`.
3. Edit: `sudo nano file`.
4. Check: `diff file.bak file`, plus the program's own checker if it has one (`netplan generate`, `visudo -c`).
5. Apply: reload or restart the service, or use a safe apply like `netplan try`.
6. Verify the effect, not just the absence of errors.

---

## 7. Storage

### Definitions

| Term | Definition |
|---|---|
| Block device | A device read and written in blocks: a disk, a partition, a USB stick. Listed by `lsblk`. |
| Disk names | `sda`, `sdb` = SATA/USB disks (in detection order), `nvme0n1` = NVMe SSD. Partitions add a number: `sda1`, `nvme0n1p1`. |
| Partition | A section of a disk, used as if it were a separate disk |
| Partition table | The map of partitions at the start of a disk. Modern disks use GPT. |
| Filesystem | The format that organizes files inside a partition: `ext4` (Linux), `vfat` (EFI boot), `ntfs` (Windows) |
| Mount point | The folder where a filesystem is attached |
| UUID | A unique ID stored inside each filesystem. It never changes, unlike `sda`/`sdb`, which can swap. |
| `/etc/fstab` | The list of filesystems to mount at boot, one per line, by UUID |
| tmpfs | A filesystem that lives in RAM (`/run`, `/tmp`). Gone at reboot. |
| Loop device | A file used as if it were a disk. Each snap package is one (`loop0`…). |
| Swap | Disk space used as emergency memory. Check with `swapon --show`. |
| SSD / HDD | Solid-state drive (no moving parts, fast) / spinning hard disk (big, slow). `ROTA 0` / `1` in `lsblk`. |
| SMART | A self-monitoring system built into every drive, counting errors and wear |

### LVM

LVM (Logical Volume Manager) puts a flexible layer between partitions and filesystems, so space can be resized without repartitioning.

```text
Physical Volume (PV)   sdb3          raw space handed to LVM
  Volume Group (VG)    ubuntu-vg     a pool of space
    Logical Volume (LV) ubuntu-lv    a resizable "partition" cut from the pool
      filesystem        ext4         mounted at /
```

`lsblk` shows it as `ubuntu--vg-ubuntu--lv`. The doubled dash is how the device mapper escapes dashes inside names.

### Commands

| Command | What it does |
|---|---|
| `lsblk -f` | Disks and partitions with filesystem type, label, UUID and usage |
| `lsblk -d -o NAME,ROTA,SIZE,MODEL` | One line per disk: SSD or HDD, size, model |
| `df -h` / `df -hT` | How full each mounted filesystem is (`-T` adds the type) |
| `du -sh <dir>` | How much space one folder uses |
| `sudo du -xh --max-depth=1 / \| sort -h` | Size of each top-level folder on `/`, largest last |
| `sudo ncdu -rx /` | Interactive, browsable disk usage (`-r` = read-only, `-x` = one filesystem) |
| `sudo pvs` / `vgs` / `lvs` | LVM physical volumes / volume groups / logical volumes |
| `sudo lvextend -r -l +100%FREE <lv>` | Grow a logical volume into all free space, and the filesystem with it (`-r`) |
| `sudo mount -t ntfs3 -o ro <dev> <dir>` | Mount read-only |
| `sudo umount <dir>` | Unmount (spelled without the first "n") |
| `findmnt <dir>` | Show what's mounted at a folder |
| `sudo smartctl -H` / `-A <disk>` | Disk health verdict / detailed counters |

`df` vs `du`: `df` answers "how full is the disk?", `du` answers "which folders are filling it?".

### Worked examples from my Dell

My disks:

```text
sdb  128 GB SSD  (LITEON CV8-8E128)
├─ sdb1  1 GB    vfat   /boot/efi   boot loader the firmware starts
├─ sdb2  2 GB    ext4   /boot       kernel files
└─ sdb3  116 GB  LVM
     └─ ubuntu-lv  ext4  /          everything else

sda  1 TB HDD  (WD Blue WD10SPZX), old Windows data drive
├─ sda1  16 MB   Microsoft Reserved
├─ sda2  288 GB  ntfs
├─ sda3  200 GB  ntfs
└─ sda4  443 GB  ntfs
```

Growing `/`: the installer had given `/` only 58 GB of the 116 GB pool.

```bash
sudo vgs                                            # VFree ~58g: unused space in the pool
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /                                             # 57G → 115G
```

Exploring the old disk safely: mounted with `-o ro` (read-only), so nothing on it could change. Read-only blocks changes, not access: files can still be opened and copied. A list of every file was saved once (`find ... > ~/old-disk-files.txt`) and then searched instantly with `grep`, instead of rescanning the slow HDD.

Disk health: SMART said `PASSED`, with 0 reallocated, pending and uncorrectable sectors, 28 °C and ~11,000 power-on hours. The numbers to watch over time: IDs 5, 197, 198 (must stay 0) and 193 (head parks, rated for ~600,000).

Mistakes to avoid:
- Never format or partition a disk before checking what's on it.
- A wrong line in `/etc/fstab` can stop the server from booting. Back it up before editing.
- `PASSED` alone doesn't prove a disk is healthy. Read the counters.

---

## 8. Permissions

### Ownership

Every file has an owner (a user) and a group. `ls -l` shows both.

```text
-  rwx  r-x  r--  1  atrocity  devs  4096  Nov 29 18:51  name
|  |    |    |       |         |
|  |    |    |       owner     group
|  |    |    others: everyone else
|  |    group: members of the file's group
|  user: the owner
type: - file, d folder, l symlink
```

### What r, w and x mean

| | On a file | On a folder |
|---|---|---|
| `r` read | Read the contents | List the names inside |
| `w` write | Change the contents | Create, delete and rename files inside |
| `x` execute | Run it as a program | Enter it and reach anything inside |

- Deleting a file depends on the folder's `w`, not the file's.
- A folder with `r` but no `x`: names are visible, but every detail shows `?`, and nothing inside can be opened.

### How Linux decides

1. If I'm the owner, only the user set counts.
2. Otherwise, if I'm in the file's group, only the group set counts.
3. Otherwise, the others set counts.
4. root skips all of this.

It never falls through: `drw-rwxr-x` locks out exactly one person, the owner.

### Numbers

`r` = 4, `w` = 2, `x` = 1, added up for user, group and others.

| Number | Letters | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Programs, folders everyone may enter |
| `644` | `rw-r--r--` | Normal files and configs |
| `750` | `rwxr-x---` | Home folders on Ubuntu |
| `700` | `rwx------` | Private folders (`~/.ssh`) |
| `600` | `rw-------` | Secrets: `.env`, keys, the netplan file |
| `775` / `664` | group may write | Shared project folders and files |
| `777` | `rwxrwxrwx` | Almost always a mistake |

### chmod and chown

`chmod` with letters has three parts: who + how + what.
- Who: `u` user (owner), `g` group, `o` others (not owner!), `a` all
- How: `+` add, `-` remove, `=` set exactly
- What: `r`, `w`, `x`

```bash
chmod u+x script.sh          # owner may run it
chmod go-rwx secret.txt      # group and others get nothing
chmod u=rw,go=r file         # exactly rw-r--r--
chmod 600 .env               # the same idea with numbers
sudo chown deploy:devs file  # change owner and group (only root can change the owner)
stat file                    # permissions as letters and number
```

Letters change one thing and keep the rest. Numbers set everything at once.

### umask

The umask lists the permission bits removed from every new file and folder. New files start from `666` (never executable by accident) and folders from `777`.

| umask | New files | New folders |
|---|---|---|
| `0002` (mine) | `664` `rw-rw-r--` | `775` `rwxrwxr-x` |
| `0022` | `644` `rw-r--r--` | `755` `rwxr-xr-x` |
| `0077` | `600` `rw-------` | `700` `rwx------` |

It's bit removal, not subtraction: umask `0007` turns a `666` file into `660`. Ubuntu gives `0002` to users who have their own private group.

### Special bits

| Bit | Number | Shown as | Effect | Example |
|---|---|---|---|---|
| setuid | `4` | `s` in the user set | The program runs as its owner | `/usr/bin/passwd` can write root's `/etc/shadow` |
| setgid | `2` | `s` in the group set | On a folder: new files get the folder's group | `/srv/projects` (`2775`) |
| sticky | `1` | `t` at the end | In a shared folder, only a file's owner can delete it | `/tmp` (`drwxrwxrwt`) |

### ACLs

An ACL (Access Control List) adds permission entries beyond owner, group and others. A default ACL on a folder is inherited by everything created inside it and overrides the umask there: `sudo setfacl -d -m g:devs:rwx /srv/projects`. `ls -l` shows a `+` after the permissions of files with an ACL.

### Worked example: the shared project folder

```bash
sudo addgroup devs
sudo adduser atrocity devs
sudo adduser deploy devs
sudo mkdir -p /srv/projects
sudo chown root:devs /srv/projects
sudo chmod 2775 /srv/projects      # drwxrwsr-x
```

What the test showed:
- My new file: `rw-rw-r-- atrocity devs`. setgid gave it the group, my umask kept group write.
- deploy's file (via `sudo -u`): `rw-r--r-- deploy devs`. Right group, but sudo's umask (`0022`) removed group write, so I couldn't edit it.
- guest (not in `devs`): couldn't create anything.

Lesson: setgid fixes the group, umask decides whether the group can write. Shared folders need both.

Mistakes to avoid:
- `chmod 777` "to make it work". Find out which user needs which permission instead.
- `chmod -R` / `chown -R` on the wrong path. Read the path twice.
- Forgetting `x` on folders: a folder needs `x` to be entered.

---

## 9. Users, groups and sudo

### Definitions

| Term | Definition |
|---|---|
| UID | User ID number. Linux checks numbers, names are labels. `0` = root, `1`–`999` = system users that run services, `1000`+ = people. |
| GID | Group ID number |
| Primary group | The group a user's new files get by default. On Ubuntu, each user gets a private group with the same name. |
| Supplementary groups | Extra groups that grant access (`sudo`, `adm`, `devs`) |
| `/etc/passwd` | One line per user. Readable by all. No passwords in it, despite the name. |
| `/etc/shadow` | Password hashes. Only root (and group `shadow`) can read it. |
| `/etc/group` | Groups and their members |
| sudoers | The rules for who may use sudo, in `/etc/sudoers`. Edit only with `sudo visudo`. |

A line of `/etc/passwd`:

```text
atrocity:x:1000:1000:Atrocity:/home/atrocity:/bin/bash
name    :x:UID :GID :comment :home          :shell
```

`x` = the password lives in `/etc/shadow`. System users have the shell `/usr/sbin/nologin`, so nobody can log in as them.

### Commands

| Command | What it does |
|---|---|
| `whoami`, `id`, `groups` | Who I am, my UID and groups |
| `getent passwd <user>` / `getent group <group>` | Look up one user / group |
| `sudo adduser <user>` | Create a user, home folder (copied from `/etc/skel`) and private group |
| `sudo adduser --disabled-password <user>` | Same, with no password login at all |
| `sudo addgroup <group>` | Create a group |
| `sudo adduser <user> <group>` | Add a user to a group (same as `sudo usermod -aG <group> <user>`) |
| `sudo deluser <user> <group>` | Remove a user from a group |
| `sudo deluser --remove-home <user>` | Delete a user and their home |
| `sudo passwd <user>` | Set a password |
| `sudo passwd -S <user>` | Password status: `P` usable, `L` locked, `NP` none |
| `sudo passwd -l` / `-u <user>` | Lock / unlock the password |
| `sudo -iu <user>` | Become that user (login shell). Asks for my password. |
| `sudo -u <user> <cmd>` | Run one command as that user |
| `su - <user>` | Become that user with their password |

### sudo vs su

| | `sudo -iu guest` | `su - guest` |
|---|---|---|
| Password asked | Mine | guest's |
| Allowed for | Users permitted by sudoers (the `sudo` group) | Anyone who knows guest's password |
| Logged | Every command: who, terminal, folder, target user, command | The login only |

Ubuntu locks root's password (`passwd -S root` shows `L`). Admins use sudo, so nobody shares a root password and every admin action traces back to a person. Ubuntu 26.04's sudo is sudo-rs, a Rust rewrite with the same commands. When it refuses: `I'm sorry guest. I'm afraid I can't do that`.

### Things that surprised me

- Group changes apply at the next login. After adding myself to `devs`, `id` didn't show it until I logged out and back in. `sudo -u <user>` reads the groups fresh, so it sees changes at once.
- `usermod -G` without `-a` replaces all groups and can remove me from `sudo`. Always `-aG`.
- Locking a password (`passwd -l`) blocks password logins and `su`, but not `sudo -iu`, root or SSH keys. A full block also needs the shell set to `nologin` and the keys removed.
- Some groups are as powerful as root: `sudo`, `lxd`, and later `docker`. Only trusted admins belong in them.
- `adm` lets me read system logs without sudo.

### Worked example

1. Created `guest`, became it with `sudo -iu guest`, and confirmed: public files readable, my home and `/etc/shadow` refused, `sudo` refused.
2. Locked guest: `su - guest` failed even with the right password, `sudo -iu guest` still worked.
3. Created `deploy` with `--disabled-password` (locked from day one, it will use SSH keys) and the shared `devs` group.
4. Deleted guest: `sudo deluser --remove-home guest`.

---

## 10. Packages

### Definitions

| Term | Definition |
|---|---|
| Package | A `.deb` archive: program files plus metadata (version, dependencies, install scripts) |
| Repository | A server that hosts packages. `apt update` downloads its current list. |
| Dependency | A package another package needs. apt installs dependencies automatically. |
| Recommends | Extras a package suggests. Installed by default, skipped with `--no-install-recommends`. |
| Manual / automatic | Manual = I asked for it. Automatic = it came in as a dependency. |
| Meta-package | A package with no programs, only dependencies. `ubuntu-server` pulls in `htop`, `tmux`, `vim`, `lvm2` and more. |
| Config files (conffiles) | A package's settings in `/etc`. `remove` keeps them, `purge` deletes them. |

### The apt workflow

| Command | What it does |
|---|---|
| `sudo apt update` | Refresh the package lists. Installs nothing. |
| `sudo apt upgrade` | Install newer versions of installed packages |
| `apt list --upgradable` | What `upgrade` would update |
| `apt search <word>` / `apt show <pkg>` | Find a package / read its details |
| `apt install -s <pkg>` | Simulate: show what would happen, change nothing |
| `sudo apt install <pkg>` | Install, with dependencies |
| `sudo apt remove <pkg>` | Remove the program, keep its config |
| `sudo apt purge <pkg>` | Remove the program and its config |
| `sudo apt autoremove` | Remove dependencies nothing needs anymore |
| `sudo apt purge --autoremove <pkg>` | Both in one go |
| `sudo apt clean` / `autoclean` | Delete all / outdated downloaded package files |

### Inspecting

| Command | What it does |
|---|---|
| `dpkg -l <pkg>` | State: `ii` installed, `rc` removed but config left |
| `dpkg -L <pkg>` | Every file a package installed |
| `dpkg -S <path>` | Which package a file belongs to |
| `apt-cache rdepends --installed <pkg>` | Installed packages that depend on this one |
| `apt-mark showmanual` / `showauto` | Manual / automatic packages |
| `sudo apt-mark hold <pkg>` | Freeze a package at its current version |
| `apt list '~c'` | Packages with leftover config (`rc`) |
| `apt list '~g'` | What `autoremove` would take |

### Logs

| File | Records |
|---|---|
| `/var/log/apt/history.log` | Every apt run: date, exact command, who, packages installed/removed |
| `/var/log/dpkg.log` | Every package state change |
| `/var/log/apt/term.log` | apt's full screen output |

### Rules

- Read every list before answering `[Y/n]`. The capital letter is the default, so `Enter` means yes.
- If `ubuntu-server` (or anything unexpected) appears in a removal list, answer `n`. Removing a meta-package's dependency removes the meta-package, and the next `autoremove` then offers to delete everything it pulled in.
- Simulate first: `apt remove -s <pkg>`.
- Package names are lowercase and can differ from service names: service `ModemManager` = package `modemmanager`, `ssh.service` = package `openssh-server`.
- `apt` is for people (its output can change between versions). Scripts use `apt-get`, and that's where `-y` belongs. Never type `-y` by hand for removals.
- `Could not get lock ...` = another apt is running (often automatic updates). Wait. Never delete the lock file.

### Snaps

Snaps are a separate package system with their own commands: `snap list`, `snap list --all`, `sudo snap remove <name>`. Each snap is a compressed image mounted as a loop device, and snap keeps the previous revision for rollback.

### Worked example: `mc` from install to purge

1. `apt install -s mc`: saw what would come in.
2. `sudo apt install mc`: `mc` manual, `mc-data` automatic.
3. `sudo apt remove mc`: program gone, `/etc/mc` kept, state `rc`.
4. `sudo apt autoremove`: leftover dependencies removed.
5. `sudo apt purge mc`: config gone.

Real cleanup: `modemmanager` (no modem in this laptop). Simulation showed only `Remv modemmanager`, so it was safe. `sudo apt purge --autoremove modemmanager` removed 8 packages (including `usb-modeswitch` and the Tcl language it needed) and freed 18.9 MB.

---

## 11. Processes and services

### Processes

| Term | Definition |
|---|---|
| Process | A running instance of a program, with its own PID |
| Parent / child | A process started by another. Everything descends from PID 1. |
| Kernel thread | The kernel's own workers (`kworker`, `ksoftirqd`), shown in `top` with no memory |
| Zombie | A finished process its parent never collected. Should stay at 0. |
| Signal | A message sent to a process |

| Signal | Number | Meaning |
|---|---|---|
| `HUP` | 1 | Hang up. Many daemons reload their config on it. |
| `INT` | 2 | Interrupt, what `Ctrl + C` sends |
| `KILL` | 9 | Forced stop. Can't be caught or refused. |
| `TERM` | 15 | Polite stop, the default of `kill`. The program can clean up first. |

| Command | What it does |
|---|---|
| `ps aux` | Every process: user, PID, CPU, memory, command |
| `pgrep -a <name>` | PIDs and commands matching a name |
| `top` / `htop` | Live view (`P` sort by CPU, `M` by memory, `q` quit) |
| `kill <PID>` / `kill -9 <PID>` | Send TERM / KILL |

### systemd and units

A unit is anything systemd manages, defined by a small text file.

| Unit type | Example | What it is |
|---|---|---|
| `.service` | `cron.service` | A background program |
| `.socket` | `ssh.socket` | A port systemd listens on, starting the service when someone connects (socket activation) |
| `.timer` | `apt-daily.timer` | A schedule that starts a service |
| `.target` | `multi-user.target` | A group of units = a stage of boot |
| `.mount` | `boot.mount` | A mounted filesystem |

Where unit files live, highest priority first:
1. `/etc/systemd/system/`: mine. My own services and overrides go here.
2. `/run/systemd/system/`: generated at runtime, gone at reboot.
3. `/usr/lib/systemd/system/`: installed by packages. Never edit, updates overwrite them.

Drop-ins: small files in `<name>.service.d/` that add to or override parts of a unit. `sudo systemctl edit <name>` creates one safely. `systemctl cat <name>` shows the unit plus all its drop-ins.

### systemctl

| Command | What it does |
|---|---|
| `systemctl status <name>` | State, PID, memory, recent log lines |
| `sudo systemctl start` / `stop` / `restart <name>` | Act right now |
| `sudo systemctl enable` / `disable <name>` | Start at boot or not |
| `sudo systemctl enable --now <name>` | Enable and start in one go |
| `sudo systemctl mask <name>` | Block it completely |
| `sudo systemctl daemon-reload` | Re-read unit files after creating or editing one |
| `systemctl --failed` | Units that failed |
| `systemctl list-timers` | Scheduled jobs |
| `systemctl cat <name>` | Show the unit file |

`start` / `stop` = now. `enable` / `disable` = at boot. Two separate switches. `enable` works by creating a symlink in `/etc/systemd/system/<target>.wants/`, as named by `WantedBy=` in the unit's `[Install]` section.

### Anatomy of a unit file

```ini
[Unit]
Description=Heartbeat demo (prints a line every 10 s)

[Service]
ExecStart=/usr/local/bin/heartbeat.sh
Restart=always
RestartSec=5
User=atrocity

[Install]
WantedBy=multi-user.target
```

| Key | Meaning |
|---|---|
| `Description=` | Name shown in status and logs |
| `ExecStart=` | The exact command to run (full path) |
| `Restart=` | `no` (default), `on-failure` (restart after crashes), `always` (restart after any exit except a manual stop) |
| `RestartSec=` | Wait before restarting |
| `User=` | Run as this user, not root. Least privilege. |
| `Environment=` / `EnvironmentFile=` | Environment variables, inline or from a file |
| `UMask=` | The umask for files the service creates |
| `WantedBy=` | What `enable` hooks the unit into |

Crash-loop protection: by default, more than 5 starts within 10 seconds and systemd gives up and marks the unit `failed`.

A cgroup (control group) is the box systemd puts all of a service's processes in, children included. That's how `stop` kills them all and how `status` measures their memory.

### Worked example: my own service

1. Wrote `/usr/local/bin/heartbeat.sh` (prints the time every 10 s) and made it executable with `chmod +x`.
2. Wrote `/etc/systemd/system/heartbeat.service`, then `daemon-reload` and `start`.
3. `kill -9` the main process: systemd logged `code=killed, status=9/KILL`, waited exactly 5 s (`RestartSec`), and started a new process (PID 2204 → 2641).
4. `systemctl stop`: stayed stopped. `Restart=` only reacts to unexpected exits.
5. `enable` + reboot: running again with nobody starting it by hand.
6. Cleaned up: `disable --now`, deleted both files, `daemon-reload`.

This is exactly how a Node.js API will run in Phase 3.

---

## 12. Logs and troubleshooting

### The journal

journald collects output from every service, the kernel and the boot process into one log, the journal. `journalctl` reads it.

| Command | What it shows |
|---|---|
| `journalctl -e` | Jump to the newest entries |
| `journalctl -u <unit>` | One unit's log |
| `journalctl -u <unit> -f` | Follow live |
| `journalctl -b` / `-b -1` | This boot / the previous boot |
| `journalctl -b -p err` | Errors and worse from this boot |
| `journalctl --since "1 hour ago"` | Time filter (also `--until`) |
| `journalctl -k` | Kernel messages |
| `journalctl -t sudo` | Lines with the identifier `sudo` |
| `journalctl --list-boots` | Every boot the journal remembers |
| `journalctl --no-pager` | Print instead of opening the pager |

Priorities, most to least serious: `emerg` 0, `alert` 1, `crit` 2, `err` 3, `warning` 4, `notice` 5, `info` 6, `debug` 7.

Two things to remember:
- `err` is the label the program chose, not a verdict. On my Dell, `KHO: Failed to reserve lowmem scratch buffer` and `SGX disabled or unsupported by BIOS` are both "errors" and both harmless.
- `-u` filters by unit, not program name. A program started by another service is logged under that service.

Other logs and tools:

| Tool | Use |
|---|---|
| `sudo dmesg -T` | Kernel messages with clock times |
| `systemd-analyze` / `blame` / `critical-chain` | Boot time, slowest units, what actually held boot up |
| `/var/log/syslog` | Classic text log (written by rsyslog) |
| `/var/log/apt/history.log`, `/var/log/dpkg.log` | Package history |

### The troubleshooting method

1. Observe and measure. Don't guess (`systemd-analyze blame`, logs, `networkctl`).
2. Form a theory that explains all the evidence.
3. Test the theory with something that changes nothing.
4. Change one thing, with a backup and an undo plan.
5. Verify the effect, not the command's message. "Configuration accepted" isn't proof.
6. If it didn't work, follow the change layer by layer: the file I edited → what was generated from it → what the service actually uses.
7. Write it down: problem, cause, fix, lesson.

### Case study 1: a 2-minute boot

- Measured: `systemd-analyze blame` put `systemd-networkd-wait-online.service` at the top.
- Clue: `ip addr` showed Ethernet `enp2s0` with `NO-CARRIER` (no cable). The delay was almost exactly 2 minutes, the wait's default timeout. A delay that matches a round timeout means something is waiting, not working.
- Fix: `optional: true` for `enp2s0` in `/etc/netplan/00-installer-config.yaml`, applied with `sudo netplan try`.
- Result: ~2 minutes → ~4 seconds.

### Case study 2: apt's network wait timing out

- Symptom: `Timeout occurred while waiting for network connectivity`, 37 minutes after boot.
- Found the trigger: the daily update job's helper `apt-helper` ran the wait program directly, without netplan's boot-time options, so it waited for the cable-less Ethernet too.
- Confirmed: the bare wait failed (`exit code: 1`), the Wi-Fi-only wait succeeded (`exit code: 0`).
- First fix (remove `enp2s0` from netplan) changed nothing. Checking layer by layer showed why: `networkctl status enp2s0` said `Network File: /run/systemd/network/zzzz-dracut-default.network`. A catch-all "DHCP on every interface" file written by dracut during early boot (a known Ubuntu 26.04 bug) took over the port.
- Real fix: mask it with a file of the same name in `/etc`, which wins over `/run`: `sudo ln -s /dev/null /etc/systemd/network/zzzz-dracut-default.network`.

### Case study 3: Wi-Fi card log spam

`ath10k_pci ... AER` lines flooded the screen: the Wi-Fi card reporting errors on its PCIe link, most likely harmless corrected errors caused by link power saving (ASPM). Counting the lines per boot (`journalctl -k -b -N | grep -c AER`) proved it was unrelated to my config changes. `sudo dmesg -n 3` hides it from the console.

---

## 13. Self-test

<details>
<summary>1. What's the difference between <code>df</code> and <code>du</code>?</summary>

`df` shows how full each mounted filesystem is. `du` shows how much space specific folders use.
</details>

<details>
<summary>2. What does <code>drwxr-x---</code> mean, and what's the number?</summary>

A folder. Owner: read, write, enter. Group: read, enter. Others: nothing. `750`.
</details>

<details>
<summary>3. How can someone delete a file they aren't allowed to edit?</summary>

Deleting depends on `w` on the folder, not on the file.
</details>

<details>
<summary>4. With umask <code>0027</code>, what permissions do new files and folders get?</summary>

Files `640` (`rw-r-----`), folders `750` (`rwxr-x---`).
</details>

<details>
<summary>5. <code>systemctl stop</code> vs <code>systemctl disable</code>?</summary>

`stop` stops it now. `disable` stops it starting at boot. `disable --now` does both.
</details>

<details>
<summary>6. I edited a unit file, but systemd still runs the old version. Why?</summary>

systemd hasn't re-read it. `sudo systemctl daemon-reload`, then restart the service.
</details>

<details>
<summary>7. A service crashed. Where do I look first?</summary>

`systemctl status <name>`, then `journalctl -u <name> -b`.
</details>

<details>
<summary>8. Why does <code>/etc/fstab</code> use UUIDs instead of <code>sda2</code>?</summary>

Names like `sda` are handed out in detection order and can swap. A UUID belongs to the filesystem and never changes.
</details>

<details>
<summary>9. <code>apt remove</code> vs <code>apt purge</code>? What does <code>rc</code> mean?</summary>

`remove` keeps the config files, `purge` deletes them too. `rc` = removed, config files remain.
</details>

<details>
<summary>10. Why could <code>apt autoremove</code> offer to delete half the system?</summary>

A meta-package like `ubuntu-server` was removed (because one of its dependencies was), so everything it pulled in became "no longer required".
</details>

<details>
<summary>11. I added myself to a group, but still get "Permission denied". Why?</summary>

Group changes apply at the next login. Log out and back in, then check with `id`.
</details>

<details>
<summary>12. Why does <code>sudo echo x > /etc/file</code> fail, and what works?</summary>

The `>` is done by my own shell, which isn't root. Use `echo x | sudo tee /etc/file`.
</details>

<details>
<summary>13. <code>su - guest</code> vs <code>sudo -iu guest</code>?</summary>

`su` needs guest's password. `sudo` needs mine, is limited to users allowed by sudoers, and logs every command.
</details>

<details>
<summary>14. <code>kill</code> vs <code>kill -9</code>?</summary>

`kill` sends TERM, a polite request the program can handle and clean up after. `kill -9` sends KILL, which can't be refused.
</details>

<details>
<summary>15. A config change reported success but nothing changed. What next?</summary>

Follow it layer by layer: is the file saved, was the generated config updated, and what is the service actually using right now?
</details>

<details>
<summary>16. With <code>Restart=always</code>, when does systemd not restart a service?</summary>

When it was stopped on purpose with `systemctl stop`, or when it crash-loops past the start limit.
</details>

---

## 14. What changed on the Dell

| Change | Where | Undo |
|---|---|---|
| `/` grown to the full SSD | LVM `ubuntu-vg/ubuntu-lv` | One-way |
| `enp2s0` removed from netplan | `/etc/netplan/00-installer-config.yaml` (backups `.bak`, `.bak2`) | Restore a backup, `sudo netplan apply` |
| dracut catch-all masked | `/etc/systemd/network/zzzz-dracut-default.network -> /dev/null` | `sudo rm` it, `sudo networkctl reload` |
| ModemManager disabled, then purged | Package `modemmanager` + 7 dependencies | `sudo apt install modemmanager` |
| Installed `ncdu`, `smartmontools` | apt | `sudo apt purge <pkg>` |
| User `deploy` (password locked), group `devs` (me + deploy) | `/etc/passwd`, `/etc/group` | `sudo deluser --remove-home deploy`, `sudo delgroup devs` |
| Shared folder | `/srv/projects`, `root:devs`, `2775` | `sudo rm -r /srv/projects` |
| Practice files | `~/practice`, `~/old-disk-files.txt`, `~/old-disk.json` | `rm` |

---

## 15. Quick reference

| Task | Command |
|---|---|
| Where am I / what's here | `pwd`, `ls -la` |
| Find a file | `find / -iname "*name*" 2>/dev/null` |
| Search inside files | `grep -ri "word" /etc` |
| Disk full? | `df -h`, then `sudo ncdu -rx /` |
| Memory and CPU | `free -h`, `htop` |
| What's using a port | `sudo ss -tlnp` |
| Service state | `systemctl status <name>` |
| Service log | `journalctl -u <name> -n 50 --no-pager` |
| Errors this boot | `journalctl -b -p err` |
| Slow boot | `systemd-analyze blame \| head` |
| Install / remove | `sudo apt install <pkg>`, `sudo apt purge --autoremove <pkg>` |
| Which package owns a file | `dpkg -S <path>` |
| Who am I, which groups | `id` |
| Make a script runnable | `chmod u+x script.sh` |
| Protect a secret | `chmod 600 .env` |
| Run as another user | `sudo -u <user> <cmd>`, `sudo -iu <user>` |
| Edit a config safely | `sudo cp f f.bak`, `sudo nano f`, `diff f.bak f` |
| Battery | `upower -b` |
