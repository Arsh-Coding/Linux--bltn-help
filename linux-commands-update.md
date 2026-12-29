# Linux Server Learning: My Command Notebook

My personal reference while turning an old Dell into a self-hosted development and deployment server.
Every command I learn goes here with what it does and why I'd use it.
Questions and answers from my doubt sessions live in [linux-doubts.md](linux-doubts.md).
Phase guides (definitions, concepts, worked examples): [Phase 1: Linux administration](phase-1-linux-administration.md).
Protecting the laptop that holds the Dell key: [acer-security.md](acer-security.md).

## My setup

| Machine | Role | OS |
|---|---|---|
| Acer | Development, coding, notes | Windows |
| Dell | Server (hosting, deployment, experiments) | Ubuntu Server |

| Detail | Value |
|---|---|
| Dell username | atrocity |
| Dell hostname | atrocity-old-dell |
| Dell prompt | `atrocity@atrocity-old-dell:~$` |
| Dell LAN IP | `192.168.1.8`, reserved in the router since Dec 8 (Static DHCP, by Wi-Fi MAC). History: `.8` → `.11` on Nov 30 → back to `.8`. Lost it? See "Finding the Dell's IP" in Phase 2. |
| Acer LAN IP | `192.168.1.12` since ~Dec 10 (was `.4`). DHCP, no reservation needed: it's the client, nobody connects to it. |
| Internet | Airtel broadband, PPPoE, behind CGNAT (Dec 12): no inbound IPv4 from the internet. Each device has its own public IPv6. Path MTU 1480. |
| Log in from the Acer | `ssh dell` (`HostName` in `~/.ssh/config` must match the current IP), or `ssh atrocity@192.168.1.8` |

## Roadmap progress

- [x] Phase 1: Linux administration (done Nov 29, see "Phase 1 recap")
  - [x] Assignment 1: Get to know the machine
  - [x] Assignment 2: Storage
    - [x] Inspect disks (`lsblk`, `df`, LVM)
    - [x] Grow `/` from 57G to 115G
    - [x] Mount the old Windows disk read-only
    - [x] Check the old disk's health (`smartctl`: healthy)
    - [x] List what's on the old disk (`find` → `~/old-disk-files.txt`, searched with `grep`). Its future: decide in Phase 5.
  - [x] Installing packages with apt (`ncdu`, `smartmontools` installed)
  - [x] Editing config files (fix the boot delay: ~2 min → ~4 s)
  - [x] Assignment 3: Managing services
    - [x] Part 1: look around, control ModemManager, read logs, check SSH (not installed)
    - [x] Confirm the apt wait-online timeout cause (bare wait counts Ethernet as required)
    - [x] Fix it: removed `enp2s0` from netplan and masked dracut's catch-all `zzzz-dracut-default.network`
    - [x] Read a unit file (`systemctl cat systemd-networkd-wait-online`, with a drop-in)
    - [x] Part 2: build my own `heartbeat` service
      - [x] Script, unit file, start, watch the log
      - [x] Crash test: `kill -9`, PID 2204 → 2641, restarted after exactly 5 s
      - [x] Manual stop, enable at boot + reboot, clean up (`Unit heartbeat.service could not be found`)
  - [x] Assignment 4: Directories, users and permissions
    - [x] Part 1: filesystem tour, file management (`mkdir`, `cp`, `mv`, `rm`)
    - [x] Part 2: reading and changing permissions (`ls -l`, `chmod`, `stat`, `umask`)
    - [x] Part 3: users and groups (`id`, `adduser`, `sudo -iu`, `su`, locking, a practice user)
    - [x] Part 4: shared `/srv/projects` folder for me + `deploy` (`chown`, setgid, umask lesson). Optional: default ACL.
  - [x] Assignment 5: Removing packages
    - [x] Simulate, install and inspect `mc` (`apt install -s`, `dpkg -L`, `dpkg -S`, `apt-mark`)
    - [x] `remove` → `rc` state → `autoremove` → `purge`
    - [x] apt history, cache, snaps, getting lost output back from the logs
    - [x] Real cleanup: `modemmanager` purged with 7 dependencies, 18.9 MB freed
- [x] Phase 2: Networking and SSH (done Dec 23)
  - [x] Lesson 1: networking basics, install SSH, first login from the Acer (Nov 30). Left: confirm the fingerprint, install updates.
  - [x] Lesson 2: SSH keys, `~/.ssh/config`, turn off password login (Dec 7)
    - [x] Key made and installed, the Dell accepts it (`SHA256:cFDp...0Luk`, no passphrase)
    - [x] Log in with the key (Dec 7, 20:14: `Accepted publickey ... SHA256:cFDp...0Luk`)
    - [x] Old key's line (`I9zc...`) removed: `authorized_keys` holds only `cFDp...`
    - [x] `~/.ssh/config` on the Acer: `ssh dell` works
    - [x] Password logins off: `Permission denied (publickey).`, server offers only `publickey`
  - [x] Lesson 3: headless: fixed IP (DHCP reservation), lid close, no monitor (Dec 10)
    - [x] Part 1: MAC and lease (read-only): permanent MAC (`0`), 24 h lease from the router. `power_save` still to check.
    - [x] Part 2: reserve `192.168.1.8` in the router (Static DHCP entry #1, no name field). Confirmed by the Part 4 reboot.
    - [x] Part 3: lid close = ignore (`logind.conf.d` drop-in)
    - [x] Part 4: reboot with the lid closed, `ssh dell` still works (Dec 10: up 5 min, `.8`, `Lid closed.` and no suspend)
  - [x] Lesson 4: networking tools: routes, DNS, ports, TCP vs UDP, public vs private IP (Dec 12)
    - [x] Part 1: troubleshooting ladder (`ping`, `curl -I`): all 4 steps OK (Dec 12)
    - [x] Part 2: DNS (`resolvectl`, `getent hosts`, `dig`): TTL countdown seen in the cache
    - [x] Part 3: ports (`ss -tulpn`, `nc`): only port 22 faces the network. From the Acer: `Connection refused` with nothing listening, `Established connection` with `nc -l 5000` running. No firewall yet.
    - [x] Part 4: public vs private IP: CGNAT confirmed (router WAN ≠ public IPv4). IPv6 public per device, no NAT.
    - [x] Part 5: the path: 6 hops to Google's network, path MTU 1480 (PPPoE)
    - [x] Part 6: HTTPS: TLS 1.3 with post-quantum key exchange, ~115 ms total
  - [x] Lesson 5: firewall (UFW) (Dec 18)
    - [x] Part 1: look first (`ufw status`, app profiles)
    - [x] Part 2: deny incoming, allow SSH from `192.168.1.0/24`, enable
    - [x] Part 3: test: port 5000 times out from the Acer, SSH answers, `UFW BLOCK` in the log (router IGMP noise)
    - [x] Part 4: open and close a port. Deleted the SSH rule by mistake, restored it with `ufw insert 1` from an open session, then deleted the 5000 rule
  - [x] Lesson 6: port forwarding and reverse proxies (Dec 19)
    - [x] Part 1: router port forwarding: why CGNAT rules it out. No UPnP setting on the router's pages (Dec 19).
    - [x] Part 2: SSH tunnel: direct = timed out (UFW), through `ssh -L` = `HTTP/1.0 200 OK`, the Dell's page
    - [x] Part 3: reverse proxies: `Server: github.com`, `Server: cloudflare` + `CF-RAY ...-DEL`
  - [x] Lesson 7: reach the Dell from outside home (Tailscale), Dec 23. See doubt #17.
    - [x] Part 1: account + Tailscale on the Acer (Dec 19)
    - [x] Part 2: Tailscale on the Dell, `tailscale up`: both machines `Connected`
    - [x] Part 3: UFW rule for `tailscale0`, ping direct via the LAN, `ssh dell-ts` logs in (Dec 23)
    - [x] Part 4: the real test: Acer on phone hotspot, `ssh dell-ts` works, direct over IPv6 (no relay)
    - [x] Part 5: key expiry disabled (both machines), reboot test
- [ ] Phase 3: Backend infrastructure (Git, Node.js, Nginx, PostgreSQL, MongoDB, Redis, PM2). Started Dec 29.
  - [x] Lesson 1: Git on the server (deploy with `git pull`, roll back with tags, keep secrets out of Git)
    - [x] Part 0: Dell updates before Phase 3 (39 updates applied, rebooted Dec 29)
    - [x] Part 1: look first: `git --version` (2.53.0), the three config levels, set `user.name` and `user.email`
    - [x] Part 2: practice setup: `origin.git` (bare repo, plays GitHub), `acer-copy` (Acer dev copy), `server-copy` (Dell deployment copy)
    - [x] Part 3: deploy workflow: push from `acer-copy`, `git pull --ff-only` on `server-copy` (safe pull)
    - [x] Part 4: roll back to a tag with `git checkout v1.0`
    - [x] Part 5: lesson learned—server should not have its own commits (use deploy keys to enforce read-only pull)
    - [ ] Part 6: GitHub deploy key (when the real API repo exists, Lesson 2)
  - [x] Lesson 2: Node.js (a small Express API on `127.0.0.1:3000`)
    - [x] Part 0: check the Node.js and npm installation
    - [x] Part 1: `npm init` and project setup
    - [x] Part 2: install Express, create `app.js` and `.gitignore`
    - [x] Part 3: test locally with `curl`
    - [ ] Part 4: Git workflow (commit, tag, push)
    - [ ] Part 5: deploy to the "server" with `git pull` and `npm install`
    - [x] Part 6: SSH tunnel from the Acer (`-L 3000:127.0.0.1:3000`)
    - [ ] Part 7: environment variables (`.env` preview)
  - [ ] Lesson 3: Nginx (reverse proxy on port 80)
    - [ ] Part 0: install Nginx
    - [ ] Part 1: understand the config structure (`/etc/nginx/`)
    - [ ] Part 2: create the proxy config (`/etc/nginx/sites-available/api`)
    - [ ] Part 3: enable the site (symlink in `sites-enabled/`)
    - [ ] Part 4: test and reload Nginx
    - [ ] Part 5: open port 80 in UFW for the home LAN only
    - [ ] Part 6: test from the Acer without a tunnel
    - [ ] Part 7: check the Nginx logs
    - [ ] Part 8: close port 80 (or write down why it stays open)
  - [ ] Lesson 4: PostgreSQL (a database with a user for the API)
  - [ ] Lesson 5: MongoDB (installed with RAM capped, loopback only)
  - [ ] Lesson 6: Redis (cache / session store with password, loopback only)
  - [ ] Lesson 7: PM2 (process manager, compared with systemd units from Phase 1)
- [ ] Phase 4: Docker and Docker Compose
- [ ] Phase 5: Production deployment (Nginx, HTTPS, UFW, backups)
- [ ] Phase 6: DevOps and automation (GitHub Actions, cron, monitoring)

---

## Phase 2 Lesson 4: Networking tools (deep dive)

### DNS and name resolution

| Command | What it does |
|---|---|
| `cat /etc/resolv.conf` | The resolver config: `nameserver 127.0.0.53` = ask the local resolver |
| `resolvectl status <interface>` | Which DNS servers are configured for that interface (from DHCP) |
| `resolvectl query <name>` | Look up a name through the resolver |
| `getent hosts <name>` | The lookup every program uses: checks `/etc/hosts` first, then DNS |
| `dig <name>` | Direct DNS query, skipping `/etc/hosts` and the local cache |
| `dig <name> +short` | Just the answer, no extra info |
| `dig @<server> <name>` | Ask a specific DNS server directly |
| `dig <name> <type>` | Specific record type: `A` (IPv4), `AAAA` (IPv6), `MX` (mail), `NS` (authoritative), `CNAME` (alias), `TXT` (text) |
| `dig +tcp <name>` | Use TCP instead of UDP for the query |
| `dig +trace <name>` | Follow the full lookup path: root → TLD → authoritative server |

DNS record types in one table:

| Type | Holds | Example |
|---|---|---|
| `A` | IPv4 address | `google.com` → `142.250.x.x` |
| `AAAA` | IPv6 address | `google.com` → `2404:6800:...` |
| `CNAME` | Alias to another name | `www.google.com` → `www-dl.google.com` |
| `MX` | Mail servers for the domain | `gmail.com` → `10 aspmx.l.google.com` |
| `NS` | Authoritative nameservers | `google.com` → `ns1.google.com`, `ns2.google.com`... |
| `TXT` | Free text (domain verification, SPF, DKIM) | `_acme-challenge.example.com` → validation token |
| `SOA` | Start of Authority: who manages the domain | The primary nameserver, serial, refresh rate |

### Ports and listening programs

| Command | What it does |
|---|---|
| `sudo ss -tulpn` | Every listening port: `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numbers |
| `sudo ss -tnp` | All TCP connections, not just listening |
| `nc -l <port>` | Listen on a port (test/debug tool) |
| `nc <host> <port>` | Connect to a port |
| `curl telnet://<host>:<port>` | Same as above from Windows (Acer) |
| `sudo /usr/lib/systemd/systemd-networkd-wait-online --timeout=15` | Test if the system thinks the network is "online" |
| `grep -wE "22/tcp\|53/udp" /etc/services` | Look up standard port numbers |
| `cat /proc/sys/net/ipv4/ip_local_port_range` | The ephemeral port range: random ports clients pick |

Reading `ss -tulpn` columns:

| Column | Meaning |
|---|---|
| `Netid` | `tcp` or `udp` |
| `State` | `LISTEN` (TCP, waiting), `UNCONN` (UDP, open), `ESTAB` (active connection) |
| `Local Address:Port` | Where it listens. `0.0.0.0` / `[::]` = every address (network-facing). `127.0.0.1` = only this machine (inside door) |
| `Peer Address:Port` | The other end. `*` for listeners |
| `Process` | Program name and PID |

Well-known ports (0–1023): only root can open them.
- Port 22 = SSH
- Port 53 = DNS
- Port 80 / 443 = HTTP / HTTPS
- Port 3000 = Node.js dev convention
- Port 5432 = PostgreSQL
- Port 27017 = MongoDB
- Port 6379 = Redis

### Routing and traceroute

| Command | What it does |
|---|---|
| `ip route` | The kernel's routing table: where each packet goes |
| `ip route get <addr>` | Which route and source address for one destination |
| `ip neigh` | ARP table: LAN neighbors, their MACs, state (`REACHABLE`, `STALE`, `FAILED`) |
| `tracepath -n <addr>` | Every hop to a destination. `-n` = no name lookups |
| `traceroute -d <addr>` | Same (older tool, needs `sudo apt install traceroute`). `-d` = resolve names |

### Web requests from the terminal

| Command | What it does |
|---|---|
| `curl -I <url>` | HEAD request: headers only, no body |
| `curl -IL <url>` | `-L` = follow redirects |
| `curl -sv -o /dev/null <url> 2>&1` | Verbose: connection, TLS, headers. `-o /dev/null` = throw the body away. `2>&1` = mix stderr into output |
| `curl -s -o /dev/null -w "timings" <url>` | Custom timing format with `-w`. See curl man page for fields. |
| `curl -s -o /dev/null -w "dns %{time_namelookup}s connect %{time_connect}s tls %{time_appconnect}s total %{time_total}s\n" <url>` | Cumulative timings: each one starts from the beginning |

Curl HTTP status codes:

| Code | Meaning |
|---|---|
| `2xx` | Success (`200` OK, `201` Created, `204` No Content) |
| `3xx` | Redirect (`301` Moved Permanently, `304` Not Modified) |
| `4xx` | Client error (`400` Bad Request, `401` Not logged in, `403` Forbidden, `404` Not found) |
| `5xx` | Server error (`500` Internal Error, `503` Service Unavailable) |

### HTTPS and TLS

What `curl -sv` shows about TLS:

| Line | Means |
|---|---|
| `Connected to <name> (<ip>) port 443` | TCP handshake done |
| `SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384` | TLS version and cipher suite |
| `X25519MLKEM768` | Key exchange: post-quantum hybrid (X25519 + ML-KEM-768) |
| `subject: CN=*.example.com` | The certificate name. `*` = wildcard (matches any subdomain) |
| `issuer: ... O=Let's Encrypt` | Who vouches for it. Trust chain ends at a root CA in `/etc/ssl/certs` |
| `< HTTP/2 200` | The response (HTTP version and status) |
| `alt-svc: h3=":443"` | The server also supports HTTP/3 (QUIC over UDP) |

---

## Phase 2 Lesson 5: Firewall (UFW) reference

### Status and rules

| Command | What it does |
|---|---|
| `sudo ufw status` | On/off, default policies |
| `sudo ufw status verbose` | With logging and every rule |
| `sudo ufw status numbered` | Rules with numbers, in order checked |
| `sudo ufw show added` | Rules I've added, as commands (before `enable`) |
| `sudo ufw show listening` | Every listening port and the rule that allows it |

### Adding rules

| Command | What it does |
|---|---|
| `sudo ufw default deny incoming` | Default policy for inbound |
| `sudo ufw default allow outgoing` | Default policy for outbound |
| `sudo ufw allow 22/tcp` | Allow port 22, TCP, from anywhere |
| `sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp` | SSH from the home LAN only |
| `sudo ufw allow in on tailscale0 to any port 22 proto tcp` | SSH over Tailscale interface only |
| `sudo ufw limit <rule>` | Rate-limit: drop an IP after 6 connections in 30 seconds |
| `sudo ufw deny <rule>` | Silently drop (times out) |
| `sudo ufw reject <rule>` | Send "connection refused" at once |
| `... comment 'text'` | Add a note visible in `status` |

Modifying rules:

| Command | What it does |
|---|---|
| `sudo ufw insert 1 <rule>` | Put a rule at the top (checked first) |
| `sudo ufw delete <number>` | Delete by its number from `status numbered` |
| `sudo ufw delete <rule>` | Delete by repeating the rule exactly |
| `sudo ufw reload` | Re-read rule files (not needed after each `ufw` command) |
| `sudo ufw reset` | Delete all rules and disable. Keeps a backup. |
| `sudo ufw enable` / `disable` | Switch on (and at boot) / off |

Logging and debugging:

| Command | What it does |
|---|---|
| `sudo ufw logging low` | Log blocked packets (not allowed by any rule) |
| `journalctl -k --since "1 hour ago" \| grep "UFW BLOCK"` | Blocked packets in the kernel log |
| `sudo iptables -S` | Every IPv4 rule UFW created (messy). `\| wc -l` to count. |
| `sudo iptables -L ufw-not-local -v -n` | One chain's rules as a table, with packet counters |
| `grep -- '--dport 22'` | The `--` stops grep treating `--dport` as an option |

Understanding `UFW BLOCK` lines in the log:

| Field | Example | Meaning |
|---|---|---|
| `IN=wlp3s0` | | Arrived on this interface (Wi-Fi) |
| `SRC=192.168.1.4 DST=192.168.1.8` | | From the Acer to the Dell |
| `PROTO=TCP SPT=53500 DPT=22` | | TCP, source port (client's random one), destination port 22 |
| `TTL=128` | | Windows (128). Linux starts at 64, so `64` = likely the original sender. |
| `SYN` | | First packet of a TCP connection (the handshake) |

---

## Phase 2 Lesson 6: SSH tunnels (reference)

| Command | What it does |
|---|---|
| `ssh -N -L 8080:127.0.0.1:8080 dell` | Forward port 8080 on the Acer to the Dell's loopback:8080 (the inside door). `-N` = no shell. |
| `ssh -N -L 8080:127.0.0.1:8080 -L 8081:127.0.0.1:8081 dell` | Multiple tunnels in one SSH session |
| `ssh -N -R 8080:127.0.0.1:8080 dell` | Reverse: open a port on the Dell that reaches the Acer's loopback:8080 |
| `ssh -N -D 1080 dell` | SOCKS proxy: programs that use it browse as if they were on the Dell |

Adding to `~/.ssh/config`:

```text
Host dell-web
    HostName 192.168.1.8
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    LocalForward 8080 127.0.0.1:8080
```

Then `ssh -N dell-web` opens the tunnel.

### Reverse proxies (concept)

What a reverse proxy does:

| Job | Benefit |
|---|---|
| One public door | Only 80 and 443 open. Apps stay on `127.0.0.1`. |
| Routing by name or path | Several backends behind one domain / port |
| TLS termination | Certificates in one place. Apps speak plain HTTP. |
| Static files | Served directly, faster than the app |
| Hides the backend | Visitors never see the app's port or framework |
| Rate limiting and protection | Limits before they reach my code |

---

## Phase 2 Lesson 7: Tailscale reference

### Setup

| Command | What it does |
|---|---|
| `tailscale status` | All devices in my tailnet, their Tailscale IPs, state |
| `tailscale ip -4` | Just my Tailscale IPv4 address |
| `tailscale ping <device-name>` | Ping another device in the tailnet. Shows direct vs relay. |
| `tailscale netcheck` | NAT type, IPv4/IPv6 support, nearest DERP relay latency |
| `sudo tailscale up` | Log this machine into the tailnet |
| `sudo tailscale down` | Disconnect (device stays in the tailnet) |
| `sudo tailscale logout` | Leave the tailnet (requires login again) |
| `sudo tailscale set --operator=<user>` | Set a non-root user to manage Tailscale |

UFW rule for Tailscale:

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'SSH over Tailscale'
```

Adding to `~/.ssh/config`:

```text
Host dell-ts
    HostName <dell-tailscale-ip>
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
```

Then `ssh dell-ts` works from anywhere, through Tailscale.

---

## Phase 3: Backend infrastructure

### Installation and listening (every lesson)

After installing any service:

```bash
sudo ss -tulpn | grep <service-port>     # Must show 127.0.0.1:<port>, never 0.0.0.0 or *
sudo systemctl status <service>          # active (running)
sudo systemctl is-enabled <service>      # enabled or disabled (auto-start)
```

### Git reference

| Command | What it does |
|---|---|
| `git init` | Turn a folder into a repo (creates `.git`) |
| `git init --bare` | A bare repo: no working files, only history. Plays GitHub. |
| `git clone <url> <folder>` | Copy a repo (and its history) from a URL or local path |
| `git status` | What changed since the last commit |
| `git add <files>` | Stage files for the next commit |
| `git commit -m "msg"` | Save a snapshot with a message (local only) |
| `git push` | Upload commits to the remote (`origin`). `-u origin main` on first push. |
| `git pull` | Download and merge remote commits |
| `git pull --ff-only` | Pull, but fail if a merge would be needed (safe on the server) |
| `git tag v1.0` | Mark the current commit as `v1.0` for rollback |
| `git checkout v1.0` | Check out that version (detached HEAD) |
| `git checkout main` | Back to the branch |
| `git remote -v` | Show all remotes and their URLs |
| `git branch` | List branches |
| `git switch main` | Switch to a branch (newer syntax, same as `checkout main` for branches only) |
| `git switch --detach v1.0` | Detached HEAD: check out a tag or commit |
| `git diff <file>` | Unsaved changes in that file |
| `git log --oneline | head -n 10` | Last 10 commits, one line each |

Config:

| Command | What it does |
|---|---|
| `git config --global user.name "Name"` | Set my name for all repos |
| `git config --global user.email "me@example.com"` | Set my email for all repos |
| `git config --list --show-origin` | Every setting and which file it came from |

Gitignore:

```text
# .gitignore file: patterns of things Git won't track
node_modules/
.env
*.log
dist/
.DS_Store
```

Deploy workflow (Phase 3 Lesson 1):

```text
Acer (dev)              GitHub (play)           Dell (run)
  git push  ──────────>  origin.git  <────────  git pull --ff-only
                                                    npm install
                                                    systemctl restart app
```

### Node.js and npm reference

| Command | What it does |
|---|---|
| `node --version` | The installed Node version |
| `npm --version` | npm version |
| `npm init -y` | Create `package.json` with defaults |
| `npm install <package>` | Install a package and add it to `package.json` |
| `npm install` | Install all packages listed in `package.json` (from `package-lock.json` versions) |
| `npm list` | Show installed packages and versions |
| `npm update <package>` | Upgrade to the latest version |
| `npm uninstall <package>` | Remove a package |
| `node <file.js>` | Run a JavaScript file |
| `node -e "console.log(1+1)"` | Run JavaScript from the command line |
| `npm start` | Run the script called `start` in `package.json` |
| `npm test` | Run the test script |
| `npm run <script>` | Run any custom script from `package.json` |

Basic `package.json`:

```json
{
  "name": "my-api",
  "version": "1.0.0",
  "description": "A simple Node.js API",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "test": "echo 'No tests yet' && exit 0"
  },
  "keywords": [],
  "author": "atrocity",
  "license": "MIT",
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

Basic Express app (`app.js`):

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.json({ message: 'Hello from the Dell API' });
});

app.listen(PORT, '127.0.0.1', () => {
  console.log(`API running on http://127.0.0.1:${PORT}`);
});
```

Stopping a running Node process:
- `Ctrl + C` in the terminal where it started
- Or from another terminal: `ps aux | grep node`, then `kill <PID>`

Logging and debugging:

| Command | What it does |
|---|---|
| `console.log(var)` | Print to stdout (the terminal) |
| `console.error(var)` | Print to stderr (usually also the terminal, red in some tools) |
| `echo $?` (Linux) / `echo $LASTEXITCODE` (PowerShell) | Exit code of the last command (0 = success) |

### Environment variables

| Command | What it does |
|---|---|
| `export VAR=value` (Linux) | Set a variable for this shell and its children |
| `$env:VAR = "value"` (PowerShell) | Same on Windows |
| `VAR=value node app.js` (Linux) | Run with a variable set for just that command |
| `echo $VAR` / `echo $env:VAR` | Print a variable's value |
| `env` / `Get-ChildItem env:` | List all variables |

In Node.js:

```javascript
const port = process.env.PORT || 3000;
const dbUrl = process.env.DATABASE_URL;
```

Storing secrets in a `.env` file (never commit this):

```
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
SECRET_KEY=abc123
```

Loading it in Node.js with the `dotenv` package:

```javascript
require('dotenv').config();  // at the top of app.js
const port = process.env.PORT;
```

---

## Phase 3 Lesson 2: Express API setup (walkthrough)

### On the Acer

```bash
cd ~/lab/git/acer-copy
npm init -y
npm install express
cat package.json        # confirm express is listed
```

Create `app.js`:

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.json({ message: 'Hello from the Dell API', timestamp: new Date().toISOString() });
});

app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok' });
});

app.use((req, res) => {
  res.status(404).json({ error: 'Not found' });
});

app.listen(PORT, '127.0.0.1', () => {
  console.log(`API running on http://127.0.0.1:${PORT}`);
});
```

Test locally:

```bash
node app.js
# In another terminal:
curl http://127.0.0.1:3000
curl http://127.0.0.1:3000/health
```

Then:

```bash
git add -A
git commit -m "Add Express API v1"
git tag v1.0
git push
```

### On the Dell

```bash
cd ~/lab/git/server-copy
git pull --ff-only
npm install
node app.js
```

### From the Acer, over SSH tunnel

```bash
ssh -N -L 3000:127.0.0.1:3000 dell    # one terminal: the tunnel
curl http://localhost:3000              # another: test it
curl http://localhost:3000/health
```

---

## Phase 3 Lesson 3: Nginx reverse proxy (concept and setup)

### Why Nginx

A production API lives behind a reverse proxy:

```text
                Wi-Fi
                 |
           (port 80 open)
                 |
         [Nginx on 80]        reverse proxy: TLS, routing, rate limiting
              |
       (port 3000 loopback only)
              |
         [Node.js API]
```

### Basic Nginx config

File: `/etc/nginx/sites-available/api`

```nginx
server {
    listen 80;
    server_name _;                           # accept any name on this machine

    location / {
        proxy_pass http://127.0.0.1:3000;    # forward to the upstream
        proxy_set_header Host $host;         # pass on the client's Host header
        proxy_set_header X-Real-IP $remote_addr;  # the real client IP
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  # the full chain
        proxy_set_header X-Forwarded-Proto $scheme;  # http or https
    }
}
```

Nginx commands:

| Command | What it does |
|---|---|
| `sudo apt install nginx` | Install Nginx |
| `sudo nano /etc/nginx/sites-available/api` | Create a site config |
| `sudo ln -s /etc/nginx/sites-available/api /etc/nginx/sites-enabled/api` | Enable it |
| `sudo nginx -t` | Test the config (no output = OK) |
| `sudo systemctl restart nginx` | Apply changes |
| `sudo systemctl status nginx` | Is it running? |
| `curl http://localhost` | Test from the Dell itself |

### Nginx in production (Phase 5)

When the API is real:

```bash
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
# Add HTTPS with Let's Encrypt certificates
# Set `server_name api.example.com` to match the real domain
# Move Node.js to a systemd service or PM2
```

---

## Networking debugging checklists

### Something doesn't respond: the ladder

```bash
ping -c 1 192.168.1.1              # 1. Local LAN
ping -c 1 8.8.8.8                  # 2. The internet
ping -c 1 google.com               # 3. DNS works
curl -I https://google.com         # 4. The service answers
```

| First fail | Problem |
|---|---|
| Step 1 | Wi-Fi or LAN |
| Step 2 | Router or ISP |
| Step 3 | DNS |
| Step 4 | The service or firewall |

### A port isn't reachable

```bash
sudo ss -tulpn | grep <port>       # Is anything listening?
sudo ufw status numbered           # Is there a rule allowing it?
ping <host>                        # Can I reach the machine at all?
curl -v telnet://<host>:<port>     # Try to connect (from another machine for real test)
journalctl -k | grep "UFW BLOCK"   # Firewall drops it?
```

### Something is slow

```bash
curl -w "dns %{time_namelookup}s connect %{time_connect}s tls %{time_appconnect}s total %{time_total}s\n" <url>
tracepath -n <host>                # Every hop and latency
systemctl status <service>         # Is it even running?
top                                # CPU and memory pressure
```

---

## Common Phase 3 pitfalls

### Node.js listens on `0.0.0.0` instead of `127.0.0.1`

| Problem | Symptom | Fix |
|---|---|---|
| Accidental exposure | The API is reachable from the whole Wi-Fi without Nginx | `app.listen(3000, '127.0.0.1')` in your code |
| UFW bypassed | A rule `allow 3000/tcp` opens it, but it shouldn't | Delete the UFW rule, Nginx is the only gate |
| Development habit | The command `node app.js` without an address defaults to `0.0.0.0` | Always specify the address. Set a default in `.env`. |

### Secrets in Git

| Problem | Why it's bad | Fix |
|---|---|---|
| `.env` file committed | Database passwords and API keys in the public repo forever | Add `.env` to `.gitignore` |
| Config with defaults | Branch passwords hardcoded in `app.js` | Use environment variables: `process.env.DATABASE_URL` |
| Accidentally pushed | The secret is on GitHub | Rotate the password / API key at once. GitHub detects them and warns. |

### No `.gitignore` = commits everything

```bash
# After the first mistake:
git rm --cached .env node_modules    # Remove from Git (keep local)
git commit -m "Remove secrets"
echo ".env" >> .gitignore
echo "node_modules/" >> .gitignore
git add .gitignore
git commit -m "Add .gitignore"
git push
```

---

## Saved commands for Phase 3

### Copy a file from the Dell to the Acer

```bash
scp atrocity@192.168.1.8:/path/to/file ~/Downloads/
```

### Monitor the API in real time

```bash
ssh dell "node /srv/projects/api/app.js" | tee api.log
```

### Restart after a push

```bash
ssh dell 'cd /srv/projects/api && git pull --ff-only && npm install && systemctl restart my-api'
```

---



Learn these before anything else.

| Key / command | What it does |
|---|---|
| `Tab` | Auto-completes commands and file names. Press twice to see all options. |
| `↑` / `↓` | Scroll through previous commands. |
| `Ctrl + C` | Cancel / stop the running command. |
| `q` | Quit full-screen output like `top`, `less`, `man`, `systemctl`. |
| `clear` or `Ctrl + L` | Clear the screen. |
| `command \| less` | Show long output one page at a time (`Space` = next page, `q` = quit). |
| `man command` | Full manual for a command, e.g. `man ls`. |
| `command --help` | Quick help for a command. |
| `history` | List the commands you've run. |
| `sudo command` | Run a command as administrator (root). Asks for your password. |
| `exit` | Log out of the current session. |
| `sudo reboot` | Restart the machine. |
| `sudo poweroff` | Shut the machine down. |

> When you type a password in Linux, nothing appears on screen (no dots, no stars). That's normal. Type it and press Enter.

### Reading man pages

`man` = full manual. `--help` = short summary printed straight to the terminal. Check `--help` first for a quick look, and use `man` for the details.

| Key / command | What it does |
|---|---|
| `Space` / `b` | Next page / previous page |
| `/word` then `Enter` | Search for "word" |
| `n` / `N` | Next / previous search match |
| `g` / `G` | Jump to top / bottom |
| `q` | Quit |
| `man -k keyword` | Search all man pages by keyword (run this outside `man`), e.g. `man -k battery` |

### Long output: no scrolling on the Dell's screen

The Linux console has no scrollback (`Shift` + `PageUp` was removed in kernel 5.9). Send long output somewhere you can move around in. See doubt #7 in [linux-doubts.md](linux-doubts.md).

| Command | What it does |
|---|---|
| `uname -r` | Print the kernel version |
| `command \| less` | Page through output. Same keys as `man`: `/word`, `n`, `g`/`G`, `q` |
| `command 2>&1 \| less` | Same, including error messages. `1` = normal output, `2` = errors, `2>&1` merges them |
| `command \| head -n 20` | First 20 lines only |
| `command \| tail -n 20` | Last 20 lines only |
| `command \| grep word` | Only lines containing "word" |
| `command > file.txt` | Save output to a file instead of the screen (overwrites) |
| `command \| tee file.txt` | Show output on screen and save it to a file |
| `tmux` | Shell with its own scrollback. Scroll: `Ctrl` + `b`, then `[`, then `PageUp`/arrows. `q` stops scrolling, `exit` leaves tmux |

### Text size on the Dell's screen

The console has no zoom (`Ctrl` + `+` does nothing). Change the font instead. See doubt #6 in [linux-doubts.md](linux-doubts.md).

| Command | What it does |
|---|---|
| `ls /usr/share/consolefonts \| grep 32x16` | List the big console fonts available |
| `setfont Lat15-TerminusBold32x16` | Switch to a big bold font now (resets on reboot). Add `sudo` if it complains. |
| `setfont` | Back to the default font |
| `sudo dpkg-reconfigure console-setup` | Pick font and size permanently: `UTF-8` → `Guess optimal character set` → `TerminusBold` → `16x32` |

Over SSH or in Kiro, the Windows app draws the text, so `Ctrl` + `=` / `Ctrl` + `-` / `Ctrl` + `0` work as usual.

### Reading the prompt

```text
atrocity@dell:~$
   |      |   | |
   |      |   | +-- $ = normal user   (# = root user)
   |      |   +---- current folder    (~ = your home folder, /home/atrocity)
   |      +-------- hostname          (the machine's name)
   +--------------- username
```

---

## Saved commands

### Battery status

```bash
upower -i $(upower -e | grep BAT)
```

- `upower -e` lists power devices (battery, AC adapter).
- `| grep BAT` passes that list to `grep`, which keeps only lines containing "BAT".
- `$( ... )` runs the inner command first and drops its result into the outer command.
- `upower -i <device>` shows details for that one device.

Look at: `state` (charging / discharging / fully-charged), `percentage` (current charge), `capacity` (battery health compared to when it was new).

Other useful lines:
- `charge-start-threshold` / `charge-end-threshold`: the battery starts charging below the first number and stops at the second. My Dell is set to 75% / 80%. That's ideal for a laptop that stays plugged in 24/7, because sitting at 100% all the time wears out and can swell an old battery.
- `History (rate)`: power draw in watts. My Dell idles at about 5 W, which costs very little to run 24/7.

Shortcut (same output, built into newer upower versions):

```bash
upower -b
```

- `-b` / `--battery`: shows details for all battery devices without needing `-e` and `grep`. See doubt #1 in [linux-doubts.md](linux-doubts.md).

Other upower options:

| Command | What it does |
|---|---|
| `upower -e` | List every power device path (battery, AC adapter, etc.) |
| `upower -d` | Dump details for all devices, not just the battery |
| `upower -v` | Show the upower version |

If you get `command not found`:

```bash
sudo apt install upower
```

Energy lines (my Dell, on battery):

| Line | Value | Meaning |
|---|---|---|
| `energy` | 10.17 Wh | Charge left right now. |
| `energy-full` | 26.94 Wh | What a full charge holds today. |
| `energy-full-design` | 42.00 Wh | What it held when new. 26.94 ÷ 42.00 = 64% = `capacity`. |
| `energy-rate` | 5.31 W | Current power draw. |
| `time to empty` | 1.9 hours | 10.17 Wh ÷ 5.31 W ≈ 1.9 h. |

Is the charger actually connected?

```bash
upower -i $(upower -e | grep line_power)   # look for "online: yes"
ls /sys/class/power_supply/                 # lists power devices, e.g. AC  BAT0
cat /sys/class/power_supply/AC/online       # 1 = plugged in, 0 = not
```

`/sys` is a virtual folder where the kernel shows hardware info as tiny text files. Nothing in it is stored on disk.

No-install alternative (shows current charge % only):

```bash
cat /sys/class/power_supply/BAT*/capacity
```

---

## Phase 1: Linux administration

### Assignment 1: Get to know the machine

Run each command on the Dell. Read the output before moving on.

#### 1. Operating system

```bash
cat /etc/os-release
```

`cat` prints a file's contents. `/etc` is where Linux keeps system configuration. This file describes the installed OS.
Look for: `PRETTY_NAME` and `VERSION` (e.g. `24.04 LTS`). LTS = Long Term Support, which means 5 years of security updates.

"Linux version" can mean two things:
- The distribution (distro): Ubuntu, with its version like `26.04.1 LTS`. This is the whole package of programs, tools and settings.
- The kernel: Linux itself, the core that talks to the hardware, with its own version number like `6.x` or `7.x`. Ubuntu ships its own build of it. Driver problems (like the ath10k AER spam) depend on the kernel version.

| Command | What it shows |
|---|---|
| `cat /etc/os-release` | Distro name and version. Works on every modern distro. |
| `lsb_release -a` | Distro version in four short lines: `Distributor ID`, `Description`, `Release`, `Codename`. If it says `command not found`, use `cat /etc/os-release`. |
| `hostnamectl` | Hostname, OS, kernel, architecture and hardware model, all in one screen. |
| `uname -r` | Kernel version only (`-r` = release), e.g. `6.8.0-45-generic`. |
| `uname -a` | Everything `uname` knows (`-a` = all): kernel name, hostname, kernel version, build date, architecture. |

Reading a kernel version like `6.8.0-45-generic`:
- `6.8.0`: the upstream Linux version (major.minor.patch).
- `-45`: Ubuntu's build number. It goes up with each kernel security update.
- `-generic`: the kernel flavour. `generic` is Ubuntu's standard one.

After a kernel update, `uname -r` keeps showing the old version until you reboot, because the running kernel only changes at boot.

#### 2. CPU

```bash
lscpu
```

Lists processor details. Output is long, so try `lscpu | less`.
Look for:
- `Architecture`: `x86_64` (Intel/AMD 64-bit)
- `Model name`: the exact CPU
- `CPU(s)`: total logical cores (threads)
- `Thread(s) per core`: 2 means Hyper-Threading is on
- `Virtualization`: `VT-x` (Intel) or `AMD-V`. Needed if you ever want to run virtual machines.

#### 3. RAM

```bash
free -h
```

`-h` = human-readable (GB/MB instead of bytes).
Look for: `total` and `available` on the `Mem:` row. Ignore `free`; Linux uses spare RAM as cache and hands it back when needed, so `available` is the real number. `Swap:` is disk space used as emergency RAM.

#### 4. Disks

```bash
lsblk
```

Lists block devices (disks and partitions) as a tree.
Look for:
- `NAME`: `sda` (SATA disk) or `nvme0n1` (NVMe SSD). Partitions are `sda1`, `sda2`...
- `SIZE` and `TYPE` (`disk`, `part`, `lvm`)
- `MOUNTPOINTS`: where it's attached in the filesystem. `/` is the root of everything.

If you see `ubuntu--vg-ubuntu--lv` and it's much smaller than the disk, the installer left space unused. That's a common default and we'll fix it later.

Other columns and rows:
- `loop0`, `loop1`...: snap packages. Each snap is a compressed read-only image mounted as a fake disk. Not real disks, ignore them.
- `RM`: 1 = removable (USB stick). `RO`: 1 = read-only.
- `MAJ:MIN`: internal device numbers the kernel uses. Ignore.

#### 5. Network

```bash
ip addr
```

Lists network interfaces and their IP addresses.
Look for:
- `lo`: loopback (`127.0.0.1`), the machine talking to itself. Always present.
- Ethernet interface: usually `enp...` or `eno...`
- Wi-Fi interface: usually `wlp...` or `wlan0`
- `inet 192.168.x.x/24` on the real interface: the Dell's private LAN IP. Write it down.
- `state UP` means the interface is connected.

Shortcut that prints just the IP:

```bash
hostname -I
```

How to read my output:

| Part | Example from my Dell | Meaning |
|---|---|---|
| Interface name | `enp2s0`, `wlp3s0` | `en` = Ethernet, `wl` = wireless. `p2s0` = where it sits on the motherboard (PCI bus 2, slot 0). |
| `<...UP,LOWER_UP>` | `wlp3s0` | `UP` = turned on in software. `LOWER_UP` = physically connected. |
| `NO-CARRIER` / `state DOWN` | `enp2s0` | Turned on, but no cable plugged in. |
| `link/ether` | `10:5b:ad:...` | MAC address: the hardware ID of the network card. |
| `altname` | `wlx<wifi-mac>` | An alternative name for the same interface: `wlx` + the MAC address without colons. |
| `inet 192.168.1.8/24` | `wlp3s0` | IPv4 address. `/24` means the first 3 numbers are the network (`192.168.1.x`), so the LAN has up to 254 devices. Same as subnet mask `255.255.255.0`. |
| `brd 192.168.1.255` | | Broadcast address: sends to every device on the LAN at once. |
| `dynamic` + `valid_lft 83197sec` | | The router handed out this IP via DHCP. The lease lasts ~23 hours, then gets renewed. The IP can change. |
| `inet6 2401:...` `scope global` | | A public IPv6 address. Reachable from the internet unless the router or a firewall blocks it. Don't post it publicly. |
| `inet6 fe80::...` `scope link` | | Link-local IPv6. Only works on the local network. Every interface gets one. |
| `mtu 1500` | | Biggest packet size in bytes. 1500 is standard. |

My result: Wi-Fi (`wlp3s0`) is connected at `192.168.1.8`. Ethernet (`enp2s0`) has no cable.

My own MAC is low risk to share, but the router's MAC (the BSSID) can reveal where I live through Wi-Fi location databases. `iw dev wlp3s0 link` shows which network the Wi-Fi is connected to, with the router's MAC on the `Connected to` line. Hide that line before sharing. See doubt #11 in [linux-doubts.md](linux-doubts.md).

#### 6. Running services

```bash
systemctl --type=service --state=running
```

`systemctl` controls systemd, the program that starts and manages background services. Press `q` to exit.
Look for: `ssh.service` (remote login), `cron.service` (scheduled jobs), `systemd-networkd` / `NetworkManager` (networking).

What's running on my Dell (22 services):

| Service | What it does | Needed? |
|---|---|---|
| `chrony` | Keeps the clock accurate over the internet (NTP). HTTPS certificates, logs and JWT tokens all depend on correct time. | Yes |
| `cron` | Runs scheduled jobs (backups, cleanups). Used in Phase 6. | Yes |
| `dbus` | Message bus that lets system programs talk to each other. | Yes |
| `getty@tty1` | Shows the `login:` prompt on the screen. | Yes |
| `polkit` | Decides which users are allowed to do privileged actions. | Yes |
| `systemd-logind` | Manages logins and sessions. Also handles the power button and laptop lid. | Yes |
| `systemd-udevd` | Detects hardware when it appears (USB sticks, disks). | Yes |
| `user@1000` | My personal service manager. `1000` is my user ID (the first user created). | Yes |
| `systemd-journald` | Collects all logs. Read them with `journalctl`. | Yes |
| `rsyslog` | Also writes logs as text files in `/var/log/` (e.g. `/var/log/syslog`). | Yes |
| `systemd-networkd` | Manages network interfaces. Configured by netplan (`/etc/netplan/`). | Yes |
| `systemd-resolved` | DNS: turns names like `google.com` into IP addresses. | Yes |
| `networkd-dispatcher` | Runs scripts when the network changes. | Yes |
| `netplan-wpa-wlp3s0`, `wpa_supplicant` | Handle Wi-Fi login (the password handshake). | Yes, on Wi-Fi |
| `snapd` | Manages snap packages. | Yes |
| `unattended-upgrades` | Installs security updates automatically. | Yes |
| `thermald` | Intel thermal control, keeps the CPU from overheating. | Yes |
| `upower` | Battery info (what `upower -b` asks). | Yes, on a laptop |
| `udisks2` | Disk management helper. | Optional |
| `ModemManager` | Controls mobile broadband (SIM card) modems. | No, no modem |
| `multipathd` | Multiple paths to enterprise SAN storage. | No, not on a laptop |

Not in the list: `ssh.service`. On recent Ubuntu, SSH uses socket activation: `ssh.socket` listens on port 22 and only starts `ssh.service` when someone connects. So check the socket (see Assignment 3).

#### 7. Live resource usage

```bash
top
```

A live dashboard of CPU, RAM and processes. Press `q` to quit.
Useful keys while it's running:
- `P`: sort by CPU
- `M`: sort by memory
- `1`: show each CPU core separately

Header lines:
- `load average`: three numbers (1, 5, 15 minute averages). Lower than your core count = healthy.
- `Tasks`: number of processes
- `%Cpu(s)`: `us` = user programs, `sy` = system, `id` = idle
- `MiB Mem`: RAM in megabytes

How to read my `top` (idle Dell, 1 hour after boot):

| Line | My value | Meaning |
|---|---|---|
| `up 1:06` | | Time since boot (1 h 6 min). |
| `1 user` | | Logged-in sessions. |
| `load average` | `0.03, 0.04, 0.00` | Average number of processes wanting the CPU over the last 1 / 5 / 15 minutes. With 8 threads, 8.0 = fully busy. 0.03 = basically asleep. |
| `Tasks` | `178 total, 1 running, 177 sleeping, 0 zombie` | Sleeping = waiting for work, which is normal. Zombie = a finished process its parent never cleaned up. Should stay 0. |
| `%Cpu(s)` | `99.9 id` | `us` user programs, `sy` kernel, `ni` low-priority programs, `id` idle, `wa` waiting for disk (high = disk is the bottleneck), `hi`/`si` hardware/software interrupts, `st` stolen by a hypervisor (VMs only). |
| `MiB Mem` | `7319 total, 577 used, 472 buff/cache` | `buff/cache` is RAM borrowed for disk caching and given back when needed. |
| `avail Mem` | `6741.9` | The real "how much can I still use" number. |
| `MiB Swap` | `0.0 used` | Good. Swap in use means RAM is running short. |

Process columns:

| Column | Meaning |
|---|---|
| `PID` | Process ID. Unique number, used with `kill`. |
| `USER` | Who owns it. |
| `PR` / `NI` | Priority / niceness. NI goes from -20 (most important) to 19 (least). `rt` = real-time, top priority. |
| `VIRT` | Memory the process has reserved. Mostly ignore. |
| `RES` | RAM it really uses right now (KiB). This is the one to watch. |
| `SHR` | Part of `RES` shared with other processes (libraries). |
| `S` | State: `R` running, `S` sleeping, `I` idle kernel thread, `D` waiting on disk, `Z` zombie. |
| `%CPU` | Share of one CPU thread. Can go over 100% on multi-core (800% = all 8 threads). |
| `%MEM` | Share of total RAM. |
| `TIME+` | Total CPU time used since it started. |
| `COMMAND` | Program name. |

What the list showed:
- `PID 1` is `systemd`, the first process. Every other process descends from it.
- Most rows (`kworker`, `ksoftirqd`, `migration`, `cpuhp`, `idle_inject`, `rcu_...`) are kernel threads: the kernel's own workers. They show `0` memory and low PIDs. Many come in 8 copies (`/0` to `/7`), one per CPU thread.
- `top` itself shows up at 0.3% CPU. Measuring the system costs a tiny bit of it.

Next tool: `htop` is a friendlier `top` with colours, mouse support and per-core bars. Run `htop` (if missing: `sudo apt install htop`). Inside it, `F10` or `q` quits and `Shift + K` hides kernel threads.

### My Dell's specs (from Assignment 1)

| Item | Value |
|---|---|
| Ubuntu version | 26.04.1 LTS "Resolute Raccoon" (security updates until 2031) |
| CPU model | Intel Core i5-8250U (8th gen, 15 W laptop chip), 1.6 GHz base / 3.4 GHz boost |
| Cores / threads | 4 cores / 8 threads (Hyper-Threading on) |
| Virtualization (VT-x / AMD-V) | VT-x supported (`vmx` flag present) |
| RAM total | 7.1 GiB usable (8 GB installed, some reserved for built-in graphics). 6.6 GiB available at idle. 4 GiB swap. |
| Disk 1: `sdb` | LITEON CV8-8E128, 128 GB SATA **SSD** (`ROTA 0`). Holds Ubuntu. `/` grown to 115G (7.5G used, 102G free). |
| Disk 2: `sda` | WDC WD10SPZX (WD Blue), 1 TB 2.5" 5400 RPM laptop **HDD** (`ROTA 1`). 3 old Windows NTFS partitions labelled "New Volume", holding ~390 GB of old files. SMART: `PASSED`, 0 bad sectors, 11,263 power-on hours, 28 °C. |
| Model / BIOS | Dell Inspiron 7572, BIOS 1.11.0. UEFI boot, Secure Boot off, PTT (Intel's built-in TPM) on. `F12` at the Dell logo = one-time boot menu (pick a boot device, or BIOS Setup). |
| Graphics | Intel UHD Graphics 620 (`00:02.0`, driver `i915`, drives the screen) + NVIDIA GeForce MX150 (`01:00.0`, GP108M, Pascal). The NVIDIA card is unused on a server, and its `nouveau` driver crashes at boot on kernel `7.0.0-56` (troubleshooting log), so it's being blocked with `modprobe.blacklist=nouveau` (Dec 23, to confirm). |
| Network interface (Ethernet / Wi-Fi) | Wi-Fi `wlp3s0` in use (Qualcomm Atheros card, driver `ath10k_pci`). Ethernet `enp2s0` present, no cable. |
| LAN IP | `192.168.1.8/24` (DHCP) |
| Battery health (`capacity`) | 64% of original. Charge limit set to 75–80%. Idle draw ~5 W. |

The `Vulnerabilities:` section of `lscpu` lists known CPU security bugs (Spectre, Meltdown, etc.) and how the kernel works around them. Long lists like this are normal for an 8th-gen Intel chip. Nothing to do for a home lab.

### What this hardware can handle

CPU is plenty for this roadmap. RAM (8 GB) is the real limit, so it decides what we run.

Rough RAM budget for the final server:

| Service | Typical RAM |
|---|---|
| Ubuntu itself | ~0.6 GB (575 MiB measured at idle) |
| Docker engine | 0.1–0.2 GB |
| Nginx | < 50 MB |
| Node.js API (each) | 100–300 MB |
| Redis (small data) | < 100 MB |
| PostgreSQL | 100–500 MB |
| MongoDB | 0.5–1.5 GB once capped. By default it grabs ~50% of (RAM − 1 GB) as cache, so we'll limit it. |
| Prometheus + Grafana | 0.3–1 GB |

Total: about 3–5 GB, so the full roadmap fits.

Doesn't fit well on 8 GB: self-hosted GitLab (needs ~4 GB by itself), a Proxmox lab with many VMs, Windows VMs. That's why the roadmap uses GitHub Actions for CI/CD.

### Boot time: why is startup slow?

systemd (the program that starts all services at boot) records how long each step took. See doubt #2 in [linux-doubts.md](linux-doubts.md).

| Command | What it does |
|---|---|
| `systemd-analyze` | Total boot time split into `firmware` (BIOS), `loader` (GRUB), `kernel`, `userspace` (services). |
| `systemd-analyze blame \| head -n 15` | The 15 slowest services. `head -n 15` keeps only the first 15 lines. Services start in parallel, so slow ≠ always blocking. |
| `systemd-analyze critical-chain` | The chain of units that actually delayed boot. `@` = when it was ready, `+` = how long it took. |
| `lsblk -d -o NAME,ROTA,SIZE,MODEL` | Disk info only (`-d` = no partitions). `ROTA 1` = spinning HDD, `0` = SSD. |

### Assignment 2: Storage

#### How my disks are laid out

```text
sdb (119 GB)  - the Ubuntu disk
├─ sdb1  1 GB    -> /boot/efi   EFI partition: the bootloader the BIOS starts
├─ sdb2  2 GB    -> /boot       Linux kernel files
└─ sdb3  116 GB  -> LVM
     └─ ubuntu-lv  58 GB -> /   everything else (programs, configs, /home, Docker later)
                                 ~58 GB of sdb3 is still unused

sda (931 GB)  - old Windows disk, nothing mounted
├─ sda1  16 MB   "Microsoft Reserved" partition. Windows creates this, so this disk came from Windows.
├─ sda2  288 GB  probably an old drive letter (D:, E:...). May still hold files.
├─ sda3  200 GB
└─ sda4  443 GB
```

Confirmed with `lsblk -d -o NAME,ROTA,SIZE,MODEL` and `lsblk -f`:

```text
sdb  LITEON CV8-8E128  SSD (ROTA 0)  119 GB
├─ sdb1  vfat (FAT32)   /boot/efi   1% used
├─ sdb2  ext4           /boot      10% used
└─ sdb3  LVM2_member
     └─ ubuntu-lv  ext4  /          13% used, 46.5 GB free

sda  WDC WD10SPZX      HDD (ROTA 1)  931 GB
├─ sda1  (none)         Microsoft Reserved
├─ sda2  ntfs  "New Volume"  288 GB
├─ sda3  ntfs  "New Volume"  200 GB
└─ sda4  ntfs  "New Volume"  443 GB
```

What this tells me:
- `sda` has only data partitions: no Windows system (`C:`), no EFI, no recovery partition. So Windows used to live on the SSD (now replaced by Ubuntu), and this HDD was the D:/E:/F: data drive. My old files may still be on it.
- SSD = fast: keep the OS, Docker and databases there. HDD = big but slow (spinning laptop disk): good for backups, media and archives.
- Snap loops show `squashfs` at `100%` used. That's normal: each snap is a compressed, read-only image, always "full" by design.

Rule: never format a disk until you've checked what's on it.

#### LVM in one picture

LVM (Logical Volume Manager) is a flexible layer between partitions and filesystems. It lets you resize space without repartitioning.

```text
sdb3          Physical Volume (PV)  raw space handed to LVM
  ubuntu-vg   Volume Group (VG)     a pool of space (116 GB)
    ubuntu-lv Logical Volume (LV)   a resizable "partition" cut from the pool (58 GB)
      /       mount point           where you actually use it
```

`lsblk` shows `ubuntu--vg-ubuntu--lv` with double dashes. That's the same thing as `/dev/ubuntu-vg/ubuntu-lv`. The device mapper doubles any `-` inside a name so it can use a single `-` to separate the VG name from the LV name.

#### Command reference

| Command | What it does |
|---|---|
| `lsblk -f` | `lsblk` plus filesystem info: `FSTYPE` (`ext4`, `vfat`, `ntfs`, `LVM2_member`), `LABEL`, `UUID`, free space, `FSUSE%` |
| `lsblk -d -o NAME,ROTA,SIZE,MODEL` | One line per disk (`-d` = no partitions, `-o` = pick columns). `ROTA 1` = spinning HDD, `0` = SSD |
| `df -h` | Disk free: size, used, available and `Use%` for each mounted filesystem |
| `df -hT` | Same, plus a `Type` column (`ext4`, `vfat`, `tmpfs`) |
| `df -h /` | Only the filesystem that holds `/` |
| `sudo pvs` | LVM physical volumes: which partitions feed LVM, `PFree` = unused |
| `sudo vgs` | LVM volume groups: `VSize` = total pool, `VFree` = unused space in the pool |
| `sudo lvs` | LVM logical volumes and their sizes |
| `du -sh <folder>` | Disk usage of one folder (`-s` = total only, `-h` = human-readable) |
| `sudo du -xh --max-depth=1 / \| sort -h` | Size of every top-level folder, smallest to largest |
| `du -sh *` | Size of each item in the current folder |
| `du -h --max-depth=1 ~ \| sort -h` | Each folder in home, sorted by size. `-d 1` is the short form of `--max-depth=1` |
| `du -ah <folder>` | `-a` = include individual files, not just folders |
| `du -sh <folder> 2>/dev/null` | Hide `Permission denied` errors. `2` = error output, `/dev/null` = discard it |

#### Step 1: SSD or HDD?

```bash
lsblk -d -o NAME,ROTA,SIZE,MODEL
```

`ROTA` = "rotational". `1` = spinning hard disk, `0` = SSD. `MODEL` is the drive's brand and model.
Expected: `sdb` (Ubuntu) is an SSD. `sda` (1 TB) could be either.

#### Step 2: What filesystem is on each partition?

```bash
lsblk -f
```

A filesystem is the format that organizes files on a partition. Common ones:

| `FSTYPE` | Used by |
|---|---|
| `vfat` | EFI boot partition. FAT32 is readable by every BIOS. |
| `ext4` | Linux's standard filesystem |
| `LVM2_member` | A partition handed over to LVM |
| `ntfs` | Windows drives (C:, D:...) |
| _(blank)_ | No filesystem, e.g. the 16 MB Microsoft Reserved partition |

Also shown: `LABEL` (the name you gave a drive in Windows, like "Data"), `UUID` (a unique ID Linux uses to find a partition even if its name changes), `FSAVAIL` and `FSUSE%` (only for mounted ones).

#### Step 3: How full is each mounted filesystem?

```bash
df -hT
```

Columns: `Filesystem` (device), `Type`, `Size`, `Used`, `Avail`, `Use%`, `Mounted on`.

Rows to ignore: `tmpfs` (lives in RAM and is cleared on reboot) and `efivarfs` (BIOS settings exposed as files).
Rows that matter: `/dev/mapper/ubuntu--vg-ubuntu--lv` on `/`, `/dev/sdb2` on `/boot`, `/dev/sdb1` on `/boot/efi`.

My result before growing: `/` is `57G` size, `7.5G` used, `47G` available, `14%`.

The RAM-based (`tmpfs`) rows on my Dell:

| Mounted on | What it is |
|---|---|
| `/run` | Runtime data for running services (PID files, sockets). Recreated every boot. |
| `/dev/shm` | Shared memory that programs use to pass data to each other quickly. |
| `/tmp` | Temporary files. On this Ubuntu it lives in RAM, so everything in `/tmp` disappears on reboot. Never keep anything important there. |
| `/run/user/1000` | My own runtime folder (user ID 1000). |
| `/run/credentials/...` | Secrets systemd hands to individual services. |

Cleaner view without the RAM rows:

```bash
df -h -x tmpfs -x efivarfs      # -x = exclude this filesystem type
df -h -t ext4                   # -t = only show this filesystem type
```

Options are case-sensitive. `df -hT` (capital T) adds a Type column. `df -ht` (lowercase t) fails with "option requires an argument", because `-t` expects a type after it, like `-t ext4`.

`Size` here (~57G) is a little smaller than `lsblk` (58.1G). The filesystem keeps some room for its own bookkeeping and reserves 5% for root, so the system can still work when a normal user fills the disk.

#### Step 4: How much space is LVM holding back?

```bash
sudo pvs
sudo vgs
sudo lvs
```

Expected: `pvs` shows `/dev/sdb3` with `PFree` ~58g. `vgs` shows `ubuntu-vg` with `VSize` ~116g and `VFree` ~58g. `lvs` shows `ubuntu-lv` at ~58g.

#### Step 5: Grow `/` to use the whole SSD

Only run this if `sudo vgs` shows `VFree` around 58g.

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

- `lvextend`: make a logical volume bigger
- `-l +100%FREE`: add all the free space left in the volume group
- `-r`: also resize the filesystem inside it, so the new space is actually usable. Without `-r` the LV grows but `df` still shows the old size.
- Safe while the system is running, and no data is touched. It's one-way (shrinking `/` later is hard), which is fine here.

Expected output: `Size of logical volume ubuntu-vg/ubuntu-lv changed from <58.10 GiB ... to <116.20 GiB`, then a line from `resize2fs` (the ext4 resize tool) saying the filesystem is now bigger.

Check:

```bash
df -h /          # Size ~114G instead of ~57G
sudo vgs         # VFree now 0
lsblk            # ubuntu--vg-ubuntu--lv now ~116G
```

#### Step 6: What's using the space?

`df` answers "how full is the disk?". `du` answers "which folders are filling it?".

```bash
du -sh ~
sudo du -xh --max-depth=1 / | sort -h
```

- `du -sh ~`: total size of your home folder.
- `-x`: stay on this one filesystem. Skips `/boot`, `/proc`, `/sys` and other mounts that aren't really on this disk.
- `--max-depth=1`: one line per top-level folder instead of every file.
- `| sort -h`: sort by size, understanding `K`, `M`, `G`. The biggest ends up at the bottom.

On a fresh server, expect `/usr` (installed programs) and `/var` (logs, caches, snaps) to be the biggest. Later, Docker images will live in `/var/lib/docker` and grow fast. That's why growing `/` matters.

#### Step 7: Look inside the old Windows disk (read-only)

Mounting = attaching a partition to a folder so you can open its files. Windows gives each drive a letter (`C:`, `D:`). Linux has one tree starting at `/`, and you attach a disk onto an empty folder anywhere in it. By convention:
- `/mnt`: for disks you mount by hand
- `/media`: where removable drives (USB sticks) usually appear

Mount all three NTFS partitions read-only (`-o ro`), so nothing on them can be changed:

```bash
sudo mkdir -p /mnt/sda2 /mnt/sda3 /mnt/sda4
sudo mount -t ntfs3 -o ro /dev/sda2 /mnt/sda2
sudo mount -t ntfs3 -o ro /dev/sda3 /mnt/sda3
sudo mount -t ntfs3 -o ro /dev/sda4 /mnt/sda4
df -h /mnt/sda2 /mnt/sda3 /mnt/sda4
```

- `mkdir -p`: create the folders. `-p` = no error if they already exist (and create parent folders if needed).
- `mount -t ntfs3`: use the kernel's NTFS driver. `-o ro` = read-only.
- `df -h` on the mount folders: how full each old partition is. That's the fastest way to tell an empty partition from one full of files.

Look around:

```bash
ls /mnt/sda2
ls /mnt/sda3
ls /mnt/sda4
sudo du -sh /mnt/sda2/* | sort -h      # size of each folder. Slow on an HDD, Ctrl + C to stop.
ls "/mnt/sda2/Some Folder"             # names with spaces need quotes
```

- `$RECYCLE.BIN` and `System Volume Information` are Windows system folders. Ignore them.
- `ls` shows names with spaces or symbols inside `'single quotes'`. The quotes aren't part of the name.

#### What read-only allows

Read-only (`-o ro`) blocks changes, not access. See doubt #3 in [linux-doubts.md](linux-doubts.md).

| Action | Allowed? |
|---|---|
| Browse folders, list files | Yes |
| Open and read files | Yes |
| Copy files *from* the disk to somewhere else | Yes (copying only reads the original) |
| Edit, rename, move, delete, create | No: `Read-only file system` error, even with `sudo` |

Prove it (harmless, it just fails):

```bash
touch /mnt/sda2/test.txt      # touch = create an empty file
# touch: cannot touch '/mnt/sda2/test.txt': Read-only file system
```

Read-only is set on the mount itself, so it beats file permissions. Not even root can write to it.

Moving around and opening files:

| Command | What it does |
|---|---|
| `cd /mnt/sda2` | Go into a folder |
| `pwd` | Print the folder you're in |
| `ls -lh` | List with details: size (`-h` = KB/MB/GB), date modified |
| `ls -a` | Also show hidden files (names starting with `.`) |
| `cd "My Folder"` | Folder names with spaces need quotes. Or type `cd My` then `Tab`, and the name is filled in for you. |
| `cd ..` | Up one level |
| `cd -` | Back to the previous folder |
| `cd ~` or just `cd` | Back home |
| `file <name>` | What kind of file it is (text, JPEG image, PDF...), whatever its extension says |
| `less <name>` | Read a text file page by page (`q` to quit) |
| `head -n 20 <name>` | First 20 lines of a text file |
| `find /mnt/sda2 -iname "*.pdf"` | Search by name. `-iname` ignores upper/lower case, `*` = anything. Slow on the HDD. |
| `cp <file> ~/` | Copy a file to my home folder on the SSD |
| `cp -r <folder> ~/` | Copy a whole folder (`-r` = recursive, include everything inside) |

The server has no screen apps, so photos, videos, PDFs and Word files can't be viewed on it directly. You can identify them with `file` and list them with `ls`. Viewing them means getting them to the Acer: over the network once SSH is set up (Phase 2, e.g. `scp` or WinSCP), or on a USB stick.

The mount is temporary. After a reboot, `/mnt/sda2` is just an empty folder again until you run `mount` again. Mounting at boot needs a line in `/etc/fstab`.

#### Viewing text files with vi

`vi` (on Ubuntu, really `vim`) is the editor found on every Linux server. It has modes, which is what confuses everyone at first. See doubt #10.

| Mode | How to get there | What keys do |
|---|---|---|
| Normal (starts here) | `Esc` | Keys are commands: move, search, delete |
| Insert | `i` | Keys type text, like a normal editor |
| Command line | `:` from Normal | Type commands like `q` or `w` at the bottom, then `Enter` |

| Keys (in Normal mode) | What they do |
|---|---|
| Arrow keys (or `h` `j` `k` `l`) | Move |
| `gg` / `G` | Jump to top / bottom |
| `/word` then `Enter` | Search, `n` = next match |
| `:q` | Quit |
| `:q!` | Quit and throw away any changes. The emergency exit: `Esc`, then `:q!`, then `Enter`. |
| `:w` / `:wq` | Save / save and quit. Fails on the read-only mount (`E45: 'readonly' option is set` or "can't open file for writing"). That's the protection working. |

- For just reading, `view file.txt` opens vi in read-only mode, or use `less file.txt`.
- vi is for text only. Word, PDF, image and video files show as garbage. Check first with `file <name>`.

#### Make a list of everything on the old disk

Scanning the HDD is slow, so scan once, save the list to a file on the SSD, then search the file instantly.

```bash
find /mnt/sda2 /mnt/sda3 /mnt/sda4 -type f > ~/old-disk-files.txt
wc -l ~/old-disk-files.txt               # how many files
less ~/old-disk-files.txt                # scroll through the list (q to quit)
grep -i "resume" ~/old-disk-files.txt    # search the list, ignoring case
```

- `find <folders> -type f`: every file (not folders) under those folders, with its full path
- `>`: redirect. Send the output into a file instead of the screen. Overwrites the file if it exists. `>>` adds to the end instead.
- Nothing shows while it runs, because the output is going into the file. Wait for the prompt to come back.
- `wc -l`: word count, `-l` = count lines. One line = one file.
- `grep -i`: show only lines containing the word. `-i` = ignore upper/lower case.
- If you see `Permission denied`, put `sudo` in front of `find`. The `>` is handled by my own shell, so the list file is still owned by me, not root.

More ways to look:

```bash
find /mnt/sda2 -maxdepth 2 -type d               # folder structure, 2 levels deep
sudo apt install tree                            # optional: draws folders as a tree
tree -d -L 2 /mnt/sda2                           # -d = folders only, -L 2 = 2 levels
find /mnt -type f -iname "*.jpg" | wc -l         # how many JPG photos
find /mnt -type f -size +1G                      # files bigger than 1 GB
grep -ic "\.pdf$" ~/old-disk-files.txt           # count PDFs in the saved list (-c = count)
```

- `"\.pdf$"`: a pattern. `\.` = a real dot, `$` = end of the line, so it only matches names ending in `.pdf`.

Privacy: these lists contain my personal file and folder names. Keep them on the Dell, and never add them to the public GitHub repo.

Unmount when done:

```bash
cd ~
sudo umount /mnt/sda2 /mnt/sda3 /mnt/sda4
```

- The command is `umount` (no "n").
- `target is busy` = you (or a program) are still inside that folder. `cd ~` first.

If something goes wrong:
- `unknown filesystem type 'ntfs3'`: install the other NTFS driver with `sudo apt install ntfs-3g`, then use `-t ntfs-3g` instead of `-t ntfs3`.
- A warning that the volume is "dirty": Windows wasn't shut down cleanly (common with Fast Startup). Read-only still works for looking.

My result (mounted fine with `ntfs3`):

```text
/dev/sda2   289G  140G used  150G free  49%   /mnt/sda2
/dev/sda3   200G   97G used  104G free  49%   /mnt/sda3
/dev/sda4   444G  153G used  291G free  35%   /mnt/sda4
```

About 390 GB of old files, and this disk is probably their only copy. Don't wipe anything until I know what they are and whether the disk is healthy.

Options once I know what's there:

| Option | How | Trade-off |
|---|---|---|
| A. Keep as-is | Leave the HDD as NTFS and don't use it for the server | Safest for the files, but 1 TB sits unused. NTFS doesn't support Linux permissions, so it's a poor home for server data. |
| B. Copy off, then wipe | Copy what matters to the Acer, an external drive or the cloud. Then turn `sda` into one ext4 Linux disk. | Cleanest result. Needs somewhere to put up to 390 GB. |
| C. Shuffle and free one partition | Move `sda3`'s 97 GB into `sda4`'s 291 GB of free space. Then reformat only `sda3` (200 GB) as ext4 for the server. | No extra drive needed. But the files still have only one copy, on an old disk. |

Whatever I choose, check the disk's health first (`smartctl`, below).

Health checked: healthy (see "My HDD's result" under smartctl).

Current plan: D. Decide later. Leave the old disk untouched. The SSD's 102 GB free is enough for Phases 1–4. Revisit in Phase 5, when database backups need a home. Nothing gets formatted or deleted unless I decide to and type the commands myself (see doubt #8).

#### How Linux finds disks at boot: `/etc/fstab`

```bash
cat /etc/fstab
```

`/etc/fstab` (filesystem table) lists what gets mounted automatically at boot. One line per mount:

```text
<device>                       <mount point>  <type>  <options>  <dump>  <pass>
/dev/disk/by-uuid/2ad5d35a-... /boot          ext4    defaults   0       1
```

- Devices are listed by UUID, not by `sda2` / `sdb2`. Names like `sda` and `sdb` are handed out in the order disks are detected, and they can swap (for example after plugging in a USB drive). A UUID belongs to the filesystem itself and never changes.
- `dump`: old backup flag, always `0`. `pass`: order for the boot-time disk check (`1` = `/`, `2` = others, `0` = never).
- A wrong line in `fstab` can stop the server from booting. Always back it up before editing.

### Installing packages with apt

`apt` is Ubuntu's package manager: it downloads software from Ubuntu's servers, installs it, and keeps it updated. Like an app store for the terminal.

| Command | What it does |
|---|---|
| `sudo apt update` | Refresh the list of available packages and versions. Run it before installing. It doesn't upgrade anything. |
| `sudo apt upgrade` | Install newer versions of everything already installed. |
| `apt search <word>` | Find packages by name or description. |
| `apt show <pkg>` | Details: version, size, description, and what it depends on. |
| `sudo apt install <pkg>` | Install a package and everything it needs. |
| `sudo apt install --no-install-recommends <pkg>` | Install only what's required, skipping "recommended" extras. |
| `sudo apt remove <pkg>` | Uninstall, but keep its config files. |
| `sudo apt purge <pkg>` | Uninstall and delete its config files too. |
| `sudo apt autoremove` | Remove leftover dependencies nothing needs anymore. |
| `apt list --installed` | Everything installed. Pipe to `grep` to search, e.g. `apt list --installed \| grep ncdu`. |
| `which <command>` | Where a command's program lives, e.g. `which ncdu` → `/usr/bin/ncdu`. |

Recommends: packages can "recommend" extras that aren't strictly needed. `apt` installs them by default. `smartmontools` recommends a mail program, which pulls in a full mail server (postfix) and pops up a setup screen. `--no-install-recommends` avoids that.

#### ncdu: interactive disk usage

```bash
sudo apt update
sudo apt install ncdu
sudo ncdu -rx /             # the SSD
sudo ncdu -r /mnt/sda2      # one old Windows partition (slow, shows progress)
```

- `-x`: stay on one filesystem (same as `du -x`)
- `-r`: read-only mode, so deleting is disabled. Always use it while exploring.
- `-rr`: also blocks opening a shell from inside ncdu (`b` key).
- Why not `du`? `du` rescans every time you look at a different folder. `ncdu` scans once, shows progress, then lets you browse the results. See doubt #5 in [linux-doubts.md](linux-doubts.md).

Keys: `↑` `↓` move, `Enter` open a folder, `←` go back, `i` info about the selected item, `s` sort by size, `n` sort by name, `q` quit, `?` help. Without `-r`, `d` deletes the selected item.

ncdu measures, it doesn't open files. To look at files without losing the scan (see doubt #6):

- `b`: opens a shell inside the folder you're viewing. Use `ls -lh`, `file`, `less` there, then type `exit` to return to ncdu with the results still loaded.
- Because ncdu was started with `sudo`, that shell runs as root (prompt ends in `#`). The read-only mount protects `/mnt/sda2`, but nothing protects the rest of the system. Look, don't change, then `exit`.

Quitting (`q`) throws the scan away. Running it again rescans, but usually much faster: Linux keeps recently read folder info cached in RAM until a reboot or until the memory is needed.

Save a scan to a file, browse it any time without rescanning:

```bash
sudo ncdu -o ~/old-disk.json /mnt     # scan all three old partitions once, save to a file
ncdu -f ~/old-disk.json               # open the saved results instantly
```

- `-o <file>`: scan and save the results instead of opening the browser
- `-f <file>`: browse saved results. No scan, works even after a reboot or unmount.
- Scanning `/mnt` (no `-x`) covers `sda2`, `sda3` and `sda4` in one tree.
- It's a snapshot. Fine here, because a read-only disk can't change.

Where the file goes (see doubt #7):

- `~` = my home folder, so the file is `/home/atrocity/old-disk.json`, on the SSD. Check with `echo ~`.
- With `sudo`, my own shell expands `~` before `sudo` runs, so it's still my home, not root's (`/root`).
- It holds only names, sizes and dates. It's a map of the old disk, not a copy of the files, so it's small (a few MB to tens of MB).
- `sudo` created it, so root owns it. Check with `ls -lh ~/old-disk.json`. I can still read it, which is why `ncdu -f` works without `sudo`.
- Make it mine: `sudo chown atrocity: ~/old-disk.json` (`chown` = change owner, `atrocity:` = my user and my group).

#### smartctl: disk health

SMART is a self-monitoring system built into every drive. It counts errors and wear over the drive's life.

```bash
sudo apt install --no-install-recommends smartmontools
sudo smartctl -H /dev/sda           # overall verdict: PASSED / FAILED
sudo smartctl -A /dev/sda           # the detailed counters
sudo smartctl -a /dev/sda | less    # everything (model, age, error log)
```

`PASSED` alone isn't enough, since drives often "pass" while already wearing out. In `-A`, check the `RAW_VALUE` column:

| ID | Attribute | Healthy value | Meaning |
|---|---|---|---|
| 5 | `Reallocated_Sector_Ct` | 0 | Bad spots the drive has already swapped out |
| 197 | `Current_Pending_Sector` | 0 | Spots it's struggling to read right now |
| 198 | `Offline_Uncorrectable` | 0 | Spots it couldn't read at all |
| 9 | `Power_On_Hours` | any | Age: total hours it has been running |
| 193 | `Load_Cycle_Count` | under a few hundred thousand | How often the heads parked. Laptop drives do this a lot. |

Any non-zero value in 5, 197 or 198 means: copy anything important off this disk first, and don't trust it with backups.

Reading the `-A` table:

| Column | Meaning |
|---|---|
| `VALUE` | Current health score on the maker's scale (usually 1–200 or 1–253). Higher = better. |
| `WORST` | Lowest `VALUE` ever recorded |
| `THRESH` | If `VALUE` drops to this or below, the attribute has failed. `000` = never fails, informational only. |
| `TYPE` | `Pre-fail`: failing predicts the drive is about to die. `Old_age`: normal wear. |
| `WHEN_FAILED` | `-` = never failed |
| `RAW_VALUE` | The actual count (hours, sectors, degrees). The most useful column. |

#### My HDD's result (`/dev/sda`, WD Blue WD10SPZX)

Verdict: healthy. `PASSED`, and every error counter is 0.

| ID | Attribute | Raw | What it means for me |
|---|---|---|---|
| 5, 196 | Reallocated sectors / events | 0 | No bad spots ever swapped out |
| 197, 198 | Pending / uncorrectable sectors | 0 | Nothing it struggles to read |
| 1, 7, 200 | Read / seek / write error rates | 0 | Clean |
| 199 | `UDMA_CRC_Error_Count` | 0 | Cable and connection are fine |
| 194 | Temperature | 28 °C | Cool |
| 9 | `Power_On_Hours` | 11,263 | ~470 days of total running time |
| 240 | `Head_Flying_Hours` | 4,102 | Heads actually reading/writing. Parked the rest of the time. |
| 193 | `Load_Cycle_Count` | 246,249 | Head parks. WD rates this model for ~600,000, so ~40% used. Watch it on a 24/7 server. |
| 4 | `Start_Stop_Count` | 41,480 | Spin-downs and spin-ups, typical for a laptop drive |
| 191 | `G-Sense_Error_Rate` | 31,345 | Shocks or bumps the drive felt while running (carried around as a laptop). Not damage by itself. Sitting still as a server, this should stop growing. |
| 192 | `Power-Off_Retract_Count` | 22 | Emergency head parks from sudden power loss. Low. |
| 241 / 242 | Total LBAs written / read | 7.30 / 12.06 billion | × 512 bytes ≈ 3.7 TB written, 6.2 TB read over its life |

Healthy today doesn't mean it can't die tomorrow. Important files should always exist in at least two places (more on backups in Phase 5).

Check again every few months, and compare the numbers that matter (5, 193, 197, 198):

```bash
sudo smartctl -A /dev/sda
```

Source for the load-cycle rating: [WD10SPZX spec](https://www.zones.com/site/product/index.html?id=105133120&page_name=product_tech_spec).

### Assignment 3: Managing services

Goal: control background services with `systemctl`, read their logs with `journalctl`, and understand the unit files that define them. Part 2 builds my own service, the same way my Node.js API will run in Phase 3.

#### How it fits together

- systemd is PID 1, the first process (seen in `top`). It starts everything else at boot, keeps track of it, and can restart services that crash.
- A daemon is a background program with no screen. Names often end in `d`: `sshd`, `journald`, `thermald`.
- A unit is anything systemd manages, described by a small text file. The ending says what kind:

| Unit type | Example | What it is |
|---|---|---|
| `.service` | `cron.service` | A program running in the background |
| `.socket` | `ssh.socket` | A port systemd listens on. It starts the matching service when someone connects. |
| `.timer` | `apt-daily.timer` | A schedule that starts a service (systemd's version of cron) |
| `.target` | `multi-user.target` | A group of units = a stage of boot. `multi-user.target` = normal server boot, no GUI. |
| `.mount` | `boot.mount` | A mounted filesystem, generated from `/etc/fstab` |

- `.service` is optional in commands: `systemctl status cron` = `systemctl status cron.service`.
- Where unit files live:
  - `/usr/lib/systemd/system/`: installed by packages. Don't edit, an update overwrites them.
  - `/etc/systemd/system/`: mine. Files here win over the package ones, and my own services go here.

#### Command reference: systemctl

| Command | What it does |
|---|---|
| `systemctl status <name>` | Is it running, since when, how much memory, plus its last log lines. No `sudo` needed to look. |
| `sudo systemctl stop <name>` | Stop it now. Starts again at next boot if enabled. |
| `sudo systemctl start <name>` | Start it now. |
| `sudo systemctl restart <name>` | Stop then start. Use after changing a config file. |
| `sudo systemctl reload <name>` | Re-read config without stopping (only some services support it, e.g. Nginx). |
| `sudo systemctl enable <name>` | Start automatically at boot. Doesn't start it now. |
| `sudo systemctl disable <name>` | Don't start at boot. Doesn't stop it now. |
| `sudo systemctl disable --now <name>` | Disable and stop in one go. (`enable --now` = enable and start.) |
| `sudo systemctl mask <name>` | Block it completely, so nothing can start it. Undo with `unmask`. |
| `systemctl is-active <name>` | Prints just `active` or `inactive`. |
| `systemctl is-enabled <name>` | Prints just `enabled` or `disabled`. |
| `systemctl list-units --type=service` | Services loaded right now, running or not. |
| `systemctl list-unit-files --type=service` | Every installed service and whether it starts at boot. |
| `systemctl list-timers` | Scheduled jobs: when each one last ran and when it runs next. |
| `systemctl --failed` | Services that crashed or failed to start. |
| `systemctl cat <name>` | Print the unit file (plus any overrides). |
| `systemctl get-default` | The target the machine boots into. |
| `sudo systemctl daemon-reload` | Make systemd re-read unit files after I create or edit one. |
| `sudo systemctl edit <name>` | Override part of a package's unit file safely. Saves a small "drop-in" file in `/etc/systemd/system/<name>.service.d/`. |

#### Command reference: journalctl

journald collects the output of every service, the kernel and boot into one log (the journal). `journalctl` reads it. It opens in a pager with the same keys as `less` (`q` quits, `/word` searches).

| Command | What it does |
|---|---|
| `journalctl -e` | Open at the end (newest entries). Plain `journalctl` starts at the oldest. |
| `journalctl -r` | Newest first. |
| `journalctl -u <name> -n 20` | Last 20 lines for one unit (`-u` = unit, `-n` = number). |
| `journalctl -u <name> -f` | Follow live, like a live feed (`Ctrl + C` to stop). |
| `journalctl -b` | This boot only. `-b -1` = the previous boot. |
| `journalctl -b -p err` | Only errors and worse (`-p` = priority) from this boot. |
| `journalctl --since "1 hour ago"` | Time filter. Also `--since today`, `--since "2026-11-22 10:00"`, `--until ...`. |
| `journalctl -k` | Kernel messages only. Like `dmesg`, but kept across reboots. |
| `journalctl --no-pager` | Print straight to the screen instead of opening the pager. |
| `journalctl --disk-usage` | How much disk space the logs take. |

Priorities, most to least serious: `emerg` 0, `alert` 1, `crit` 2, `err` 3, `warning` 4, `notice` 5, `info` 6, `debug` 7. `-p err` shows `err` and everything above it.

A log line reads as: `Nov 22 10:26:35 atrocity-old-dell ModemManager[812]: <message>` = time, hostname, program`[PID]`, message.

`-u` filters by unit, not by program name. A program started by another service is logged under that service. Example: the wait-online timeout at 20:46 belonged to `apt-daily-upgrade.service`, so `-u systemd-networkd-wait-online` doesn't show it. When `-u` finds nothing, search by time (`--since` / `--until`) or by text (`| grep`).

`-- No entries --` can also just mean a typo in the unit name. List the real names with `systemctl list-units --all | grep wait`.

#### Step 1: Look around (read-only)

```bash
systemctl get-default
systemctl --failed
systemctl list-timers
systemctl list-unit-files --type=service | less
```

- `get-default`: should say `graphical.target` or `multi-user.target`. On a server without a desktop, both end up at the same text login.
- `--failed`: ideally `0 loaded units listed`.
- `list-timers`: Ubuntu's own scheduled housekeeping, such as `apt-daily` (check for updates), `logrotate` (compress and delete old logs), `fstrim` (SSD maintenance). `LAST` / `PASSED` = when it ran, `NEXT` / `LEFT` = when it runs again.
- `list-unit-files` `STATE` column: `enabled` (starts at boot), `disabled`, `static` (can't be enabled by itself, another unit or timer starts it), `masked` (blocked). `PRESET` = Ubuntu's default.

#### Step 2: Read `systemctl status`

Practise on `ModemManager`. The Dell has no SIM modem, so it's safe to stop, and turning it off is a real cleanup.

Reading `systemctl status`:

```text
● ModemManager.service - Modem Manager
     Loaded: loaded (/usr/lib/systemd/system/ModemManager.service; enabled; preset: enabled)
     Active: active (running) since ...
   Main PID: 812 (ModemManager)
     Memory: 4.2M
```

- `Loaded`: where the service's config file lives, and `enabled` / `disabled` = starts at boot or not.
- `Active`: `active (running)`, `inactive (dead)` = stopped, `failed` = crashed.
- `Main PID`: its process ID. The same number shows in `top` and `ps`.
- `Memory`: how much RAM it uses right now.
- The lines at the bottom are its most recent log entries.

#### Step 3: Control a service

```bash
systemctl status ModemManager           # look: active (running), enabled
sudo systemctl stop ModemManager
systemctl status ModemManager           # now: inactive (dead), but still enabled
sudo systemctl start ModemManager
sudo systemctl restart ModemManager
systemctl status ModemManager           # new Main PID: restart = a fresh process
journalctl -u ModemManager -n 20        # its log, including the stops/starts you just did
sudo systemctl disable --now ModemManager
systemctl is-enabled ModemManager       # disabled
systemctl is-active ModemManager        # inactive
```

- `stop` / `start` = right now. `enable` / `disable` = at boot. Two separate switches. `--now` flips both.
- `disable` prints `Removed "/etc/systemd/system/multi-user.target.wants/ModemManager.service"`. Enabling a service is just a shortcut (symlink) in that folder, and disabling deletes the shortcut. See them all: `ls /etc/systemd/system/multi-user.target.wants/`.
- Undo any time: `sudo systemctl enable --now ModemManager`.

#### Step 4: Read logs

```bash
journalctl -u ModemManager -n 20
journalctl -b -p err
journalctl --since "1 hour ago" | tail -n 20
journalctl --disk-usage
```

- `-b -p err` may show the `ath10k_pci ... AER` lines. That's the Wi-Fi issue already tracked in the troubleshooting log. Anything else in there is worth a look.
- `| tail -n 20`: only the last 20 lines. Piping into `tail` skips the pager.
- Lines cut off at the screen edge? The pager doesn't wrap long lines. Press `→` to scroll right, or add `--no-pager` so lines wrap onto the next row.

My result (boot of Nov 23, 20:09), 3 errors:

| Time | Message | Verdict |
|---|---|---|
| 20:09:50 | `kernel: KHO: Failed to reserve lowmem scratch buffer` | Harmless. KHO = Kexec HandOver, a new kernel feature that keeps memory alive while jumping straight into a new kernel without a full reboot (used by cloud hosts for live updates). Ubuntu's kernel turns it on by default and reserves memory for it at boot. I don't use kexec, so a failed reservation changes nothing. |
| 20:09:50 | `kernel: x86/cpu: SGX disabled or unsupported by BIOS.` | Harmless. SGX = Software Guard Extensions, Intel's "secure enclave" feature, used by some DRM and niche security software. The i5-8250U has it, but the Dell BIOS has it switched off. Nothing in this roadmap uses it. |
| 20:46:36 | `systemd-networkd-wait-online[1972]: Timeout occurred while waiting for network connectivity` | Worth checking. Happened ~37 minutes after boot, so it didn't slow the boot down. Something started later asked "is the network online?", and the answer never came within 2 minutes. See the troubleshooting log. |

Lesson: `err` is the priority the program chose, not a verdict. Read the message and decide. Kernel messages often use `err` for "a feature I tried isn't available here".

Sources: [KHO kernel docs](https://docs.kernel.org/7.1/admin-guide/mm/kho.html), [Ubuntu enables KHO by default (Proxmox mailing list)](https://lore.proxmox.com/pve-devel/1f8840f9-a651-41ff-b9f0-7c46fa26ed8b@proxmox.com/).

#### Step 5: Read a unit file

```bash
systemctl cat cron
systemctl cat ssh.socket
```

The first line (`# /usr/lib/systemd/system/cron.service`) is where the file lives. Then three sections:

| Section | Key | Meaning |
|---|---|---|
| `[Unit]` | `Description=` | The name shown in `status` |
| | `After=` | Start order: start after these units. Order only, not a dependency. |
| | `Wants=` / `Requires=` | Dependencies: soft (start them too) / hard (fail if they fail) |
| `[Service]` | `ExecStart=` | The exact command systemd runs |
| | `Restart=` | `no` (default), `on-failure` (restart if it crashes), `always` |
| | `User=` | Run as this user instead of root |
| | `EnvironmentFile=` | Load environment variables from a file. A `-` in front = fine if the file is missing. |
| `[Socket]` | `ListenStream=` | The port a socket listens on (`22` for SSH) |
| `[Install]` | `WantedBy=multi-user.target` | What `enable` hooks it into: "start this during normal boot" |

My example: `systemctl cat systemd-networkd-wait-online`

| Line | Meaning |
|---|---|
| `# /usr/lib/systemd/system/systemd-networkd-wait-online.service` | The main file, installed by the systemd package |
| `ConditionCapability=CAP_NET_ADMIN` | Only run if allowed to manage the network. A `Condition...` that isn't met = quietly skipped, not failed. |
| `DefaultDependencies=no` | Skip the usual automatic ordering, so it can run early in boot |
| `BindsTo=systemd-networkd.service` | Tied to networkd: if networkd stops, this stops too |
| `After=` / `Before=network-online.target` | Runs after networkd has started, and before "network is online" is announced |
| `Type=oneshot` | Runs once and exits, it's not a long-running daemon. systemd waits for it to finish before moving on. |
| `RemainAfterExit=yes` | Stays "active" after a successful exit, so it isn't run a second time |
| `WantedBy=network-online.target` | `enable` hooks it into `network-online.target` |
| `# /run/systemd/generator.late/systemd-networkd-wait-online.service.d/10-netplan.conf` | A drop-in written by netplan's generator (a small program systemd runs at every boot to create units). `/run` is in RAM, so it's rebuilt every boot. Never edit it, change the netplan YAML instead. |
| `ConditionPathIsSymbolicLink=...` | Only run if netplan enabled this unit |
| `lines 1-32` at the bottom | The pager has more below. `Space` / `↓` to keep reading, or `systemctl cat <name> --no-pager`. |

Drop-ins stack on top of the main file. Lines in a drop-in add to or replace lines in the main file, and an empty `ExecStart=` clears the original command before setting a new one.

#### Step 6: Is the SSH server installed?

We set it up properly in Phase 2.

```bash
systemctl status ssh.socket
```

- `active (listening)`: installed and waiting for connections on port 22.
- `Unit ssh.socket could not be found`: the OpenSSH server isn't installed yet.

#### My Part 1 results

| Step | Result |
|---|---|
| `systemctl --failed` | `0 loaded units listed`: nothing has crashed. |
| ModemManager | Stopped and disabled. `status` shows `inactive (dead)`. (`is-enabled` prints `disabled`, `is-active` prints `inactive`.) |
| `journalctl -b -p err` | 3 errors: KHO and SGX harmless, the wait-online timeout came from `apt-daily-upgrade` (see troubleshooting log). |
| `ssh.socket` | Not found: the OpenSSH server isn't installed. First task of Phase 2: `sudo apt install openssh-server`. |

#### Part 2: Build my own service

This is exactly how a Node.js API will run in Phase 3: a unit file, `ExecStart`, `Restart`, logs in the journal. Here the "app" is a tiny script that prints a line every 10 seconds.

Processes and signals first:

| Command | What it does |
|---|---|
| `ps aux` | Every process: `USER`, `PID`, `%CPU`, `%MEM`, `COMMAND`. `a` = all users, `u` = user-friendly columns, `x` = include ones without a terminal. |
| `ps aux \| grep heartbeat` | Find one program. The `grep heartbeat` line itself also shows up, ignore it. |
| `pgrep -a heartbeat` | Cleaner: PID and full command of matching processes. |
| `kill <PID>` | Ask a process to stop (signal `TERM`, 15). It can clean up first. |
| `kill -9 <PID>` | Force-kill (signal `KILL`, 9). It can't refuse or clean up. Simulates a crash. |

1. Write the script. `/usr/local/bin` is for programs installed by hand (apt uses `/usr/bin`).

```bash
sudo nano /usr/local/bin/heartbeat.sh
```

```bash
#!/bin/bash
# Prints one line every 10 seconds. systemd sends the output to the journal.
while true; do
  echo "heartbeat $(date +%T)"
  sleep 10
done
```

- `#!/bin/bash` (the "shebang"): tells Linux which program runs this file.
- `$(date +%T)`: runs `date` and pastes the time (`HH:MM:SS`) into the line.

2. Make it executable, and test it by hand:

```bash
ls -l /usr/local/bin/heartbeat.sh       # -rw-r--r--  (no x = can't be run)
sudo chmod +x /usr/local/bin/heartbeat.sh
ls -l /usr/local/bin/heartbeat.sh       # -rwxr-xr-x  (x = execute permission)
/usr/local/bin/heartbeat.sh             # prints a line every 10 s. Ctrl + C to stop.
```

3. Write the unit file:

```bash
sudo nano /etc/systemd/system/heartbeat.service
```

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

- `Restart=always` + `RestartSec=5`: if it dies for any reason, start it again after 5 seconds.
- `User=atrocity`: run as me, not root. A service only gets the power it needs. If it's ever hacked, the attacker isn't root.

4. Start it and watch it:

```bash
sudo systemctl daemon-reload            # systemd reads the new file
sudo systemctl start heartbeat
systemctl status heartbeat              # active (running), note the Main PID
journalctl -u heartbeat -f              # a new line every 10 s. Ctrl + C to stop watching (the service keeps running)
```

Reading `status` for my own service:
- `Loaded: ... /etc/systemd/system/heartbeat.service; disabled` = my file, not started at boot (yet).
- `CGroup:` shows two processes: `/bin/bash /usr/local/bin/heartbeat.sh` and its child `sleep 10`. A cgroup (control group) is the box systemd puts every process of a service into, children included. That's how `stop` can kill all of them, and how `Memory:` counts all of them.
- Log lines look like `heartbeat.sh[1234]: heartbeat 22:41:10`.

Tip: two terminals on the Dell. `-f` keeps the screen busy, so open a second login with `Ctrl + Alt + F2` (log in again). Watch the log on one, run commands on the other. `Ctrl + Alt + F1` goes back. Each one is a separate `tty` (terminal), and `getty@tty2` starts when you switch to it.

5. Crash it and watch systemd bring it back:

```bash
systemctl show -p MainPID --value heartbeat   # just the main PID number
pgrep -a heartbeat                      # same PID, with the full command
sudo kill -9 <PID>
systemctl status heartbeat              # "activating (auto-restart)" for 5 s, then running with a NEW PID
journalctl -u heartbeat -n 10           # "Main process exited, code=killed, status=9/KILL" ... "Scheduled restart job"
```

- `systemctl show -p <Property> --value`: print one setting of a unit, nothing else. Handy in scripts.
- Expected journal lines after the kill:

```text
heartbeat.service: Main process exited, code=killed, status=9/KILL
heartbeat.service: Failed with result 'signal'.
heartbeat.service: Scheduled restart job, restart counter is at 1.
Started heartbeat.service - Heartbeat demo (prints a line every 10 s).
```

- The leftover `sleep 10` child is cleaned up too: systemd kills everything in the cgroup before restarting.

If it doesn't start:

| Symptom | Cause | Fix |
|---|---|---|
| `status=203/EXEC` | The script isn't executable, the path in `ExecStart=` is wrong, or the `#!/bin/bash` line has a typo | `ls -l /usr/local/bin/heartbeat.sh` (needs `x`), check the path and first line |
| `Warning: The unit file ... changed on disk` | Edited the unit file without reloading | `sudo systemctl daemon-reload` |
| `Unit heartbeat.service not found` | File name or folder wrong | `ls /etc/systemd/system/heartbeat.service` |
| Log shows `heartbeat` with no time | `$(date +%T)` typed wrong (needs the `+`) | Fix the script, then `sudo systemctl restart heartbeat` |
| `Started heartbeat.service.` without ` - <description>` | `Description=` missing or misspelled under `[Unit]` | `sudo nano /etc/systemd/system/heartbeat.service`, then `sudo systemctl daemon-reload` |

My crash test result (Nov 24):

```text
Main PID before: 2204   after: 2641
18:51:04 systemd[1]: heartbeat.service: Main process exited, code=killed, status=9/KILL
18:51:04 systemd[1]: heartbeat.service: Failed with result 'signal'.
18:51:09 systemd[1]: heartbeat.service: Scheduled restart job, restart counter is at 1.
18:51:09 systemd[1]: Started heartbeat.service.
```

- New PID = a brand new process. Nothing "came back to life": systemd started a fresh copy.
- 18:51:04 → 18:51:09 = exactly 5 s, which is `RestartSec=5`. The log proves the setting works.
- `status=9/KILL` = killed by signal 9. `Failed with result 'signal'` = systemd counts that as a failure.
- `restart counter is at 1`: systemd counts restarts. Crash-loop protection: by default, more than 5 starts within 10 s and systemd gives up and marks the unit `failed` (`StartLimitBurst=5`, `StartLimitIntervalSec=10s`). With `RestartSec=5`, this service can't hit that limit.
- `Started heartbeat.service.` with nothing after it: normally the line reads `Started heartbeat.service - <Description>`. No description means the `Description=` line in `[Unit]` is missing or misspelled. Check with `systemctl cat heartbeat`. The log shows my config back to me.

Bonus: `Restart=always` vs `Restart=on-failure`

| How it ended | `always` | `on-failure` |
|---|---|---|
| `kill -9` (crash) | Restarts | Restarts |
| `kill` (signal 15 `TERM`, a polite "please stop") | Restarts | Doesn't restart: `TERM` counts as a clean stop |
| Program exits with code 0 (finished normally) | Restarts | Doesn't restart |
| Program exits with code 1 (error) | Restarts | Restarts |
| `systemctl stop` | Doesn't restart | Doesn't restart |

For an always-on API, `always` is the usual choice. `on-failure` suits jobs that are allowed to finish.

Try it: `sudo kill <PID>` (no `-9`) restarts with `always`. Then change `Restart=on-failure` in the unit file, `sudo systemctl daemon-reload`, `sudo systemctl restart heartbeat`, `sudo kill <PID>` again: it stays dead.

6. Manual stop is respected:

```bash
sudo systemctl stop heartbeat
systemctl status heartbeat              # inactive (dead), and it stays dead
```

`Restart=` only reacts to unexpected exits. `systemctl stop` is me asking, so systemd doesn't fight it.

When a service stops (or crashes), systemd logs a resource summary for that run. See doubt #12 in [linux-doubts.md](linux-doubts.md).

```text
heartbeat.service: Consumed 1.485s CPU time over 17min wall clock time, 3.4M memory peak.
```

- `CPU time`: how long the CPU actually worked for the service (all its processes added up).
- `wall clock time`: how long the service ran in real time.
- `memory peak`: the most RAM it used at once.
- 1.485 s of CPU in 17 min ≈ 0.15% of one core: mostly asleep, very light.
- `journalctl -u heartbeat | grep Consumed`: one summary line per run. While it's running, `systemctl status` shows live `Memory:` and `CPU:` lines.

7. Start at boot (optional, to see `enable` work on my own service):

```bash
sudo systemctl enable --now heartbeat   # "Created symlink ... multi-user.target.wants/heartbeat.service"
ls -l /etc/systemd/system/multi-user.target.wants/ | grep heartbeat   # the symlink enable just made
sudo reboot
systemctl status heartbeat              # running again, nobody started it by hand
journalctl -u heartbeat -b -n 5         # -b = this boot: first lines are from boot time
```

- `enable` = the `[Install]` section in action. `WantedBy=multi-user.target` told it which folder to put the symlink in.

8. Clean up:

```bash
sudo systemctl disable --now heartbeat
sudo rm /etc/systemd/system/heartbeat.service /usr/local/bin/heartbeat.sh
sudo systemctl daemon-reload
systemctl status heartbeat              # Unit heartbeat.service could not be found
```

My result: all steps done. Stopped by hand and it stayed stopped, came back by itself after a reboot once enabled, then removed. The final `status` says `Unit heartbeat.service could not be found`, which is the goal here: the error proves the cleanup worked.

What Assignment 3 taught me, in one list:
- `start`/`stop` = now, `enable`/`disable` = at boot.
- `Restart=always` brings a crashed service back. `systemctl stop` is respected.
- Every service's output lands in the journal: `journalctl -u <name>`.
- A service is just a program plus a small unit file in `/etc/systemd/system/`. Phase 3's Node.js API will get the same treatment: `ExecStart=/usr/bin/node /opt/api/server.js`, `User=`, `Restart=always`, and environment variables via `Environment=` or `EnvironmentFile=`.

### Assignment 4: Directories, users and permissions

Goal: know where things live, move files around safely, read and set permissions, create users and groups, and build a shared project folder that a `deploy` user can work in. Phase 6's automated deployments log in as `deploy`.

#### Part 1: The filesystem tour

Everything hangs off one tree that starts at `/`. There are no drive letters: disks are mounted onto folders (Assignment 2).

| Folder | What lives there | Seen so far |
|---|---|---|
| `/etc` | System-wide configuration, as plain text files | `/etc/netplan/`, `/etc/fstab`, `/etc/systemd/system/` |
| `/home` | One folder per user. `/home/atrocity` = `~` | `~/old-disk-files.txt` |
| `/root` | The root user's home (not inside `/home`) | |
| `/usr` | Installed programs and libraries. `/usr/bin` = commands, `/usr/lib` = libraries, `/usr/share` = docs, fonts | `/usr/lib/systemd/system/` |
| `/usr/local` | Software installed by hand, not by apt | `/usr/local/bin/heartbeat.sh` |
| `/opt` | Big third-party apps, each in its own folder ("optional") | |
| `/srv` | Data this machine serves: websites, project files ("service") | Part 4 |
| `/var` | Data that changes ("variable"): logs, caches, databases | `/var/log`, later `/var/lib/docker` |
| `/tmp` | Temporary files, wiped at reboot (in RAM on this Ubuntu) | |
| `/boot` | Kernel and boot loader | `/boot`, `/boot/efi` |
| `/dev` | Devices shown as files: disks, terminals, `/dev/null` | `/dev/sda`, `/dev/null` |
| `/proc`, `/sys` | Virtual: live info from the kernel, nothing stored on disk | `/proc/cmdline`, `/sys/class/power_supply` |
| `/run` | Runtime data in RAM, rebuilt every boot | `/run/systemd/network/` |
| `/mnt`, `/media` | Mount points: by hand / removable drives | `/mnt/sda2` |
| `/bin`, `/sbin`, `/lib` | Symlinks into `/usr` on modern Ubuntu | `/lib/systemd/...` |

Where a Node.js app will live, by convention: code in `/srv/<app>` or `/opt/<app>`, config in `/etc/<app>/`, data in `/var/lib/<app>/`, logs in the journal or `/var/log/<app>/`. Every Linux server follows the same layout, so any server feels familiar.

Paths:
- Absolute: starts at `/`, works from anywhere. `/home/atrocity/practice`.
- Relative: starts from where I am. `practice/api`.
- `.` = this folder, `..` = the folder above, `~` = my home, `-` (with `cd`) = the previous folder.

Tour:

```bash
cd /
ls -l /                 # note the symlinks: bin -> usr/bin
ls /etc | wc -l         # how many configs live in /etc
ls /var/log
cat /etc/hostname
cd ~
pwd
```

#### Part 1b: Managing files

| Command | What it does |
|---|---|
| `mkdir <dir>` | Create a folder. `-p` = create parent folders too, no error if it exists. |
| `touch <file>` | Create an empty file (or update the date of an existing one). |
| `echo "text" > <file>` | Write text into a file, replacing what's there. `>>` adds to the end instead. |
| `cp <src> <dest>` | Copy a file. `-r` = copy a folder with everything in it. |
| `mv <src> <dest>` | Move, and also rename. There's no separate rename command. |
| `rm <file>` | Delete a file. Forever: there's no Recycle Bin. |
| `rm -r <dir>` | Delete a folder and everything in it. |
| `rm -i` / `rm -ri` | Ask before each delete. Good while learning. |
| `rmdir <dir>` | Delete a folder only if it's empty. A safe way to remove folders. |
| `ls -a` | Show hidden files too. A name starting with `.` (like `.env`) is hidden. |
| `ls -R` / `find <dir>` | List everything inside, all levels down. |

Wildcards (the shell expands them before the command runs):
- `*` = any characters: `*.js` = every name ending in `.js`
- `?` = exactly one character
- `{a,b,c}` = brace expansion, three names: `mkdir {api,frontend}` = `mkdir api frontend`

Practice, in a folder that's safe to wreck:

```bash
mkdir -p ~/practice/{api,frontend,scripts}
cd ~/practice
ls
touch api/server.js api/.env frontend/index.html
echo "console.log('hello')" > api/server.js
cat api/server.js
ls -la api                      # .env only shows with -a. Also . and ..
cp api/server.js api/server.backup.js
cp -r api api-copy
mv api-copy api-old             # mv = rename
mv api/server.backup.js scripts/
find ~/practice                 # everything, with full paths
rm scripts/server.backup.js
rm -r api-old
rmdir frontend                  # fails: "Directory not empty"
rm -ri frontend                 # asks y/n for each step
find ~/practice
```

If `touch api/server.js` says `No such file or directory`: `touch` doesn't create folders, and `api/...` is relative to where I am. Check `pwd` (should be `/home/atrocity/practice`) and `ls` (should show `api`). No spaces inside `{api,frontend,scripts}`. See doubt #13 in [linux-doubts.md](linux-doubts.md).

| Command | What it does |
|---|---|
| `pwd` | Print working directory: the folder I'm in right now. Relative paths like `api/server.js` start from here. |

Safe deleting habits:
- Run `ls` with the exact same pattern first, check the list, then swap `ls` for `rm`.
- Watch for stray spaces. `rm -rf ~/practice /old` deletes two things. `rm -rf ~ /practice` deletes my whole home folder.
- Never type `rm -rf` on `/`, `/etc`, `/usr` or `~` itself.
- `-f` (force) = no questions, no errors. Use it only when sure.

#### Part 2: Reading permissions

```text
-  rwx  r-x  r-x  1  root  root  102  Nov 24 18:40  heartbeat.sh
|  |    |    |    |  |     |     |    |             +-- name
|  |    |    |    |  |     |     |    +-- last modified
|  |    |    |    |  |     |     +-- size in bytes
|  |    |    |    |  |     +-- group that owns it
|  |    |    |    |  +-- user that owns it
|  |    |    |    +-- number of hard links (ignore for now)
|  |    |    +-- others: everyone else
|  |    +-- group: members of the owning group
|  +-- user: the owner
+-- type: - file, d folder, l symlink
```

What `r`, `w`, `x` mean:

| | On a file | On a folder |
|---|---|---|
| `r` read | Read its contents | List the names inside (`ls`) |
| `w` write | Change its contents | Create, delete and rename files inside |
| `x` execute | Run it as a program | Enter it (`cd`) and reach anything inside |

- Deleting a file depends on the folder's `w`, not the file's.
- Linux checks one set only: if I'm the owner, the user bits. Otherwise, if I'm in the group, the group bits. Otherwise, the others bits.
- root skips these checks. That's why `sudo` can read the netplan file.

Permissions as numbers: `r` = 4, `w` = 2, `x` = 1. Add them up for each of user, group, others.

| Number | Letters | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Programs, folders everyone may enter |
| `644` | `rw-r--r--` | Normal files and configs |
| `700` | `rwx------` | Private folders, e.g. `~/.ssh` |
| `600` | `rw-------` | Secrets: `.env`, SSH keys, the netplan file |
| `775` / `664` | group can write too | Shared project folders and files |
| `777` | `rwxrwxrwx` | Everyone can do everything. Almost always a mistake. |

| Command | What it does |
|---|---|
| `ls -l <file>` / `ls -ld <dir>` | Permissions of a file / of a folder itself (`-d` = don't list its contents) |
| `stat <file>` | All metadata: size, type, inode, permissions as number and letters (`Access: (0644/-rw-r--r--)`), owner, and the `Access` / `Modify` / `Change` / `Birth` times. `Modify` = content changed, `Change` = metadata (permissions, owner, name) changed. See doubt #15. |
| `stat -c '%a %A %U %n' <file>` | Only the fields I pick: number perms, letter perms, owner, name. Handy in scripts. |
| `chmod u+x <file>` | Add execute for the user (owner). Format: who (`u` user, `g` group, `o` others, `a` all) + how (`+` add, `-` remove, `=` set exactly) + what (`r` `w` `x`). `o` = others, not owner. See doubt #14. |
| `chmod u=rw,go=r <file>` | Set exactly, with letters: `rw-r--r--` (= `644`). Commas combine changes. |
| `chmod go-rwx <file>` | Remove everything for group and others |
| `chmod 600 <file>` | Set exactly, with numbers |
| `chmod -R ...` | Recursive. Careful: files and folders usually need different bits. |
| `umask` | The bits removed from every new file and folder (see below) |
| `echo $PATH` | The folders the shell searches for commands |

umask: new files start from `666` and new folders from `777`, and the umask bits are removed (removed, not subtracted: see doubt #15 for every value).
- `0002` → files `664` (`rw-rw-r--`), folders `775`. Ubuntu's usual default for normal users. Mine.
- `0022` → files `644`, folders `755`. Classic default for root and services.
- `0077` → files `600`, folders `700`. Fully private.
- `umask 0077` changes it for the current shell only. `umask -S` shows it in letters.

`./script.sh`: the shell only looks for commands in the folders listed in `$PATH`. The current folder isn't one of them, on purpose (a file named `ls` in some folder can't hijack `ls`). So `./` means "the one in this folder". `heartbeat.sh` lived in `/usr/local/bin`, which is in `$PATH`, so it would have run by name alone.

Practice:

```bash
cd ~/practice
umask
ls -l api/.env                  # readable by everyone on this machine: bad for a secrets file
chmod 600 api/.env
ls -l api/.env                  # -rw-------
stat api/.env

echo '#!/bin/bash' > scripts/hello.sh
echo 'echo "script ran as $(whoami)"' >> scripts/hello.sh
cat scripts/hello.sh
./scripts/hello.sh              # Permission denied: no x
chmod u+x scripts/hello.sh
./scripts/hello.sh              # script ran as atrocity

chmod u-r api/server.js
cat api/server.js               # Permission denied, even though I own it
sudo cat api/server.js          # works: root skips the checks
chmod u+r api/server.js

chmod u-w api
touch api/new.js                # Permission denied: can't create in the folder
rm api/server.js                # also denied: deleting needs the folder's w
chmod u+w api

mkdir locked
touch locked/file.txt
chmod u-x locked
ls -l locked                    # names show, every detail is "?": r without x
cd locked                       # Permission denied
cat locked/file.txt             # Permission denied
chmod u+x locked
```

- Single quotes around `'#!/bin/bash'`: in double quotes, bash treats `!` as a history shortcut. Single quotes keep everything literal.
- `$(whoami)` inside single quotes is written into the file as-is, so it runs later, when the script runs.

My Part 2 results (Nov 28):

`umask` = `0002`. So every new file starts as `664` (`rw-rw-r--`) and every new folder as `775` (`rwxrwxr-x`). Proof, `locked/file.txt` right after `touch`:

```text
-  rw-  rw-  r--  1  atrocity  atrocity  0  Nov 28 18:50  file.txt
   u    g    o       owner     group     size (empty, made by touch)
```

- `api/.env` started exactly like that, `-rw-rw-r--`: others could read it. After `chmod 600` it's `-rw-------`, owner only. Check with `ls -l api/.env`.
- Why it was still fairly safe before: `ls -ld ~` shows `drwxr-x---`. Others get no `x` on my home folder, so they can't even reach the file. On a server, app folders like `/srv/<app>` are usually `755`, so there `chmod 600` on `.env` is the only thing protecting the secrets. Lock both layers.
- `ls -l locked` showed full details, so it ran while the folder still had `x` (after `chmod u+x`, or the `u-x` didn't apply). Redo below.

The locked folder, step by step:

```bash
cd ~/practice
chmod u-x locked
ls -ld locked        # drw-rwxr-x: group and others still have x, the owner doesn't
ls -l locked         # owner is locked out anyway: ? ? ? for every detail
cd locked            # Permission denied
chmod u+x locked
ls -l locked         # full details again
```

Linux uses only the owner's set for the owner, even when group and others have more. So `drw-rwxr-x` locks out exactly one person: me.

#### Part 3: Users and groups

- Every user has a UID (user ID number) and a primary group, and can be in more groups. Linux checks the numbers, the names are labels.
- UID `0` = root. `1`–`999` = system users that run services (`systemd-network`, `syslog`, `_apt`). `1000`+ = people. I'm `1000`.
- On Ubuntu, each user gets a private group with the same name (`atrocity` user, `atrocity` group).

The user database:
- `/etc/passwd`: one line per user. No passwords, despite the name.
- `/etc/group`: groups and their members.
- `/etc/shadow`: password hashes. Only root can read it.

A line from `/etc/passwd`:

```text
atrocity:x:1000:1000:Full Name,,,:/home/atrocity:/bin/bash
name    :x:UID :GID :comment     :home          :shell
```

`x` = the password is in `/etc/shadow`. System users have shell `/usr/sbin/nologin`, so nobody can log in as them.

| Command | What it does |
|---|---|
| `whoami` | My username |
| `id` / `id <user>` | UID, primary group and every group |
| `groups` | My groups |
| `getent passwd <user>` | That user's line from the user database |
| `getent group <group>` | That group's line: `name:x:GID:member1,member2` |
| `cut -d: -f1,3,7 /etc/passwd` | Name, UID and shell of every user. `-d:` = split on `:`, `-f` = which fields. |
| `sudo adduser <user>` | Create a user, home folder and private group. Asks for a password and some optional details (Enter skips them). |
| `sudo adduser --disabled-password <user>` | Same, but no password login at all. Good for accounts like `deploy`, which will use SSH keys (Phase 2). |
| `sudo addgroup <group>` | Create a group |
| `sudo adduser <user> <group>` | Add a user to a group (Debian's friendly way) |
| `sudo usermod -aG <group> <user>` | Same thing. `-a` = append. `-G` without `-a` replaces all groups and can drop me out of `sudo`. |
| `sudo deluser <user> <group>` | Remove a user from a group |
| `sudo deluser --remove-home <user>` | Delete a user and their home folder |
| `sudo passwd <user>` | Set or change a password |
| `sudo -iu <user>` | Become that user (a full login shell, in their home). `exit` to come back. Uses my password. |
| `sudo -u <user> <command>` | Run one command as that user |
| `su - <user>` | Become that user with their password |
| `sudo -l` | What I'm allowed to run with sudo |

sudo:
- Members of the `sudo` group can run anything as root. The rule lives in `/etc/sudoers` (`%sudo ALL=(ALL:ALL) ALL`).
- Edit it only with `sudo visudo`. It checks the syntax before saving, and a broken sudoers file means no sudo for anyone.
- The `[sudo: authenticate] Password:` prompt is sudo-rs, the Rust rewrite of sudo that Ubuntu switched to in 25.10. Same commands.

Group changes take effect at the next login. After adding myself to a group, `id` won't show it until I log out and back in. `sudo -u <user>` looks the groups up fresh, so it sees changes at once.

`su` vs `sudo`:

| | `su - guest` | `sudo -iu guest` |
|---|---|---|
| Whose password | guest's | mine |
| Who's allowed | Anyone who knows guest's password | Only users the sudoers rules allow (the `sudo` group) |
| Logged | Login only | Every command, with who ran it |
| As root | `su -` = become root with root's password. Ubuntu's root has no password, so this fails. | `sudo -i` = root shell with my password |

Ubuntu's choice: root's password is locked, and admins use `sudo`. Nobody shares one root password, and every admin action is traced back to a person.

More account commands:

| Command | What it does |
|---|---|
| `ls -l /etc/passwd /etc/shadow` | `passwd` is readable by all (`-rw-r--r--`), `shadow` only by root and group `shadow` (`-rw-r-----`) |
| `sudo passwd -S <user>` | Password status: `P` = has a password, `L` = locked, `NP` = no password |
| `sudo passwd -l <user>` | Lock the password. Password logins and `su` stop working. Account and files stay. |
| `sudo passwd -u <user>` | Unlock |
| `ls -la /etc/skel` | The template files (`.bashrc`, `.profile`, `.bash_logout`) copied into every new user's home |

- Locking only blocks the password. `sudo -iu <user>` still works, because sudo checks my password, not theirs. And SSH keys (Phase 2) keep working too. To fully block someone, also lock their keys or set shell to `nologin` (`sudo usermod -s /usr/sbin/nologin <user>`).
- The installer puts the first user in some extra groups. Common ones: `sudo` (admin), `adm` (read system logs, which is why `journalctl` showed everything without `sudo`), `cdrom`, `dip`, `plugdev`, `lxd`, `users`.

Practice, with a throwaway user called `guest`:

1. Who am I?

```bash
whoami
id
getent group sudo                     # who may use sudo
getent passwd atrocity
cut -d: -f1,3,7 /etc/passwd | tail -n 15
ls -l /etc/passwd /etc/shadow
sudo passwd -S root                   # root  L ...: root's password is locked
```

2. Create the practice user:

```bash
sudo adduser guest                    # password twice (invisible), then Enter through name/phone, then Y
id guest                              # uid=1001(guest) gid=1001(guest) groups=1001(guest)
getent passwd guest
ls -ld /home/*                        # every home: drwxr-x--- = private
ls -la /home/guest                    # Permission denied: it's guest's private folder
sudo ls -la /home/guest               # root can: .bashrc .profile .bash_logout, copied from /etc/skel
```

3. Become guest and hit the walls:

```bash
sudo -iu guest                        # now I'm guest (prompt: guest@atrocity-old-dell:~$)
whoami
id
pwd                                   # /home/guest
cat /etc/hostname                     # works: public file (644)
ls /home/atrocity                     # Permission denied
cat /etc/shadow                       # Permission denied
sudo ls                               # refused at once: "I'm sorry guest. I'm afraid I can't do that"
exit                                  # back to atrocity
journalctl -t sudo -n 10              # the last 10 sudo log lines, including the refusal
```

4. `su` and locking:

```bash
su - guest                            # guest's password this time
exit
sudo passwd -l guest                  # lock
sudo passwd -S guest                  # guest L ...
su - guest                            # Authentication failure
sudo -iu guest                        # still works: sudo used MY password
exit
sudo passwd -u guest                  # unlock
```

Keep `guest` for now: Part 4 uses it as the outsider who must be refused. It gets deleted at the end of Part 4.

My Part 3 results, step 1 (Nov 28):

```text
uid=1000(atrocity) gid=1000(atrocity) groups=1000(atrocity),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),101(lxd)
atrocity:x:1000:1000:Atrocity:/home/atrocity:/bin/bash
sudo:x:27:atrocity
-rw-r--r-- 1 root root   1746 Nov 20 19:06 /etc/passwd
-rw-r----- 1 root shadow  946 Nov 20 19:15 /etc/shadow
root L 2026-08-26 0 99999 7 -1
```

My groups:

| GID | Group | Lets me |
|---|---|---|
| 1000 | `atrocity` | My private group, only me in it |
| 4 | `adm` | Read system logs (`/var/log/*`, the full journal) without `sudo` |
| 24 | `cdrom` | Use a CD/DVD drive |
| 27 | `sudo` | Run anything as root. `getent group sudo` = only me. |
| 30 | `dip` | Set up dial-up / PPP connections (historic) |
| 46 | `plugdev` | Mount removable devices like USB sticks |
| 100 | `users` | General group for regular users |
| 101 | `lxd` | Manage LXD containers. Root-equivalent: an `lxd` member can start a container that mounts the host's `/` and change any file. Same story for the `docker` group in Phase 4. Only trusted admins go in these groups. |

`/etc/shadow` is `-rw-r----- root shadow`: root can write, group `shadow` can read (a few login helpers run in that group), others get nothing. `/etc/passwd` is `644`, readable by every user, because programs like `ls` need it to turn UIDs into names.

`passwd -S` fields:

| Field | My root | Meaning |
|---|---|---|
| 1 | `root` | User |
| 2 | `L` | Status: `L` locked, `P` has a usable password, `NP` no password |
| 3 | `2026-08-26` | Date of the last password change. Probably when the Ubuntu install image was built, not my install day (Nov 20). |
| 4 | `0` | Minimum days between password changes |
| 5 | `99999` | Maximum days before a change is forced. 99999 ≈ never. |
| 6 | `7` | Days of warning before it expires |
| 7 | `-1` | Days after expiry before the account is disabled. `-1` = never. |

Step 2 results (Nov 29):

```text
uid=1001(guest) gid=1001(guest) groups=1001(guest),100(users)
drwxr-x--- 6 atrocity atrocity 4096 Nov 29 18:00 /home/atrocity
drwxr-x--- 2 guest    guest    4096 Nov 29 18:01 /home/guest
```

- `guest` = UID 1001 (the next free one after me), private group 1001, plus `users`. adduser on this Ubuntu adds every new person to `users`. Check the setting: `grep -iE "EXTRA_GROUPS|USERS_GID" /etc/adduser.conf`.
- Both homes are `drwxr-x---` (`750`): owner full, own group read/enter, others nothing. So guest can't look into my home, and I can't look into guest's without `sudo`.
- The number after the permissions, on a folder = 2 + its subfolders (each folder links to itself as `.`, and each subfolder links back with `..`). `guest` = 2 = no subfolders yet. `atrocity` = 6 = 4 subfolders (like `practice`, `.cache`, `.local`). On a file it's usually 1.

`sudo ls -la /home/guest`:

```text
total 20
drwxr-x--- 2 guest guest 4096 Nov 29 18:01 .
drwxr-xr-x 4 root  root  4096 Nov 29 18:01 ..
-rw-r--r-- 1 guest guest  220 Nov 29 18:01 .bash_logout
-rw-r--r-- 1 guest guest 3771 Nov 29 18:01 .bashrc
-rw-r--r-- 1 guest guest  807 Nov 29 18:01 .profile
```

- `total 20` = disk space used by the listed entries, in KB. Five entries × one 4 KB block each = 20.
- `.` = `/home/guest` itself. `..` = `/home`, owned by root, `755`: everyone can see which homes exist, but not go inside them.
- The three files came from `/etc/skel`, now owned by guest:

| File | Runs when | Does |
|---|---|---|
| `.profile` | At login | Sets up the environment (adds `~/bin` to `$PATH` if it exists) and loads `.bashrc` |
| `.bashrc` | Every new interactive bash shell | Prompt, colours, history size, aliases like `ll` (= `ls -alF`) |
| `.bash_logout` | At logout | Clears the screen on the console, so the next person can't read it |

Add something to everyone's future home: put it in `/etc/skel` before creating the user. Existing users aren't affected.

Step 3 results (Nov 29), as guest:

| Command | Result | Why |
|---|---|---|
| `whoami`, `pwd` | `guest`, `/home/guest` | `sudo -iu` = a full login as guest, starting in guest's home |
| `cat /etc/hostname` | `atrocity-old-dell` | Public file, `644` |
| `ls /home/atrocity/` | `cannot open directory ... Permission denied` | My home is `750`: others get no `r` or `x` |
| `cat /etc/shadow` | `Permission denied` | `640 root shadow`: guest is neither |
| `sudo ls` | `sudo: I'm sorry guest. I'm afraid I can't do that` | No sudoers rule for guest |

- The refusal is sudo-rs's version of classic sudo's `guest is not in the sudoers file. This incident will be reported.` The wording is HAL 9000's line from *2001: A Space Odyssey* ("I'm sorry, Dave...").
- No password was asked first: sudo-rs checked the rules, found nothing for guest, and refused straight away.

Reading the sudo log:

```text
sudo[2311]: pam_unix(sudo:session): session opened for user root(uid=0) by atrocity(uid=1000)
sudo[2311]: atrocity : TTY=/dev/tty1 ; PWD=/home/atrocity ; USER=root ; COMMAND=/usr/bin/ls -la /home/guest
sudo[2311]: pam_unix(sudo:session): session closed for user root
sudo[2324]: atrocity : TTY=/dev/tty1 ; PWD=/home/atrocity ; USER=guest ; COMMAND=/usr/bin/bash
sudo[2324]: pam_unix(sudo-i:session): session closed for user guest
```

| Part | Meaning |
|---|---|
| `atrocity :` | Who ran sudo |
| `TTY=/dev/tty1` | Which terminal: tty1 = the Dell's own screen (`Ctrl + Alt + F1`). Over SSH it will say `/dev/pts/0`. |
| `PWD=/home/atrocity` | The folder they were in |
| `USER=root` / `USER=guest` | Who the command ran as |
| `COMMAND=/usr/bin/ls -la /home/guest` | The exact command, with its full path |
| `pam_unix(...): session opened / closed` | PAM (Pluggable Authentication Modules) is the shared login library used by `sudo`, `su`, `login` and SSH. `sudo-i` = the session from `sudo -i`. |

- Every sudo command is recorded: who, where, as whom, what. That's the audit trail admins rely on, and the reason Ubuntu uses sudo instead of a shared root password.
- `sudo -iu guest` shows up as `COMMAND=/usr/bin/bash`: becoming a user = starting their shell.
- The refusal didn't show up in my `grep -i sudo` output. sudo-rs logs denied attempts too, by default, so it was probably scrolled off the screen or missed. The console has no scrollback, so output should end in `| tail`, `| less`, or use `journalctl -n`. Check: `journalctl -t sudo --since today | grep -i guest`. `-t sudo` = only lines whose identifier is `sudo`.

Source: [sudoers-rs man page](https://manpages.ubuntu.com/manpages/resolute/man5/sudoers-rs.5.html) (logs successful and unsuccessful attempts to syslog).

Step 4 results (Nov 29), locking:

| Command | Result |
|---|---|
| `sudo passwd -l guest` | `passwd: password changed.` |
| `sudo passwd -S guest` | `guest L 2026-11-29 0 99999 7 -1`: locked. Last change = today, when adduser set it. |
| `su - guest` (correct password) | `su: Authentication failure` |
| `sudo -iu guest` | Worked: sudo checked my password, not guest's |
| `sudo passwd -u guest` | `passwd: password changed.` = unlocked |

- How locking works: `passwd -l` puts a `!` in front of the password hash in `/etc/shadow`. A hash starting with `!` can never match, so every password fails, even the right one. `-u` removes the `!`. The password itself never changes, despite the "password changed" message.
- Peek without printing the whole hash: `sudo getent shadow guest | cut -c1-10`. Locked starts `guest:!$y$`, unlocked `guest:$y$`. `$y$` = yescrypt, the hashing method Ubuntu uses.
- Real use: someone leaves the team. Lock first (instant, reversible, files kept), delete later.
- Locking isn't a full block: root, sudo and SSH keys still get in. Full block = lock + `sudo usermod -s /usr/sbin/nologin <user>` + remove their SSH keys.

Part 3 done.

`cut` mistake: I typed `cut -d: f1,3,4`. Missing the `-` before `f`, so `cut` read `f1,3,4` as a file name and complained it had no `-f`, `-c` or `-b`. Correct: `cut -d: -f1,3,7 /etc/passwd | tail -n 15`. Field 4 would be the GID, field 7 the shell.

#### Part 4: A shared project folder

Goal: `/srv/projects`, where I and `deploy` can both create and edit files, and nobody else can.

```bash
sudo addgroup devs
sudo adduser --disabled-password deploy      # Enter through the questions
sudo adduser atrocity devs
sudo adduser deploy devs
getent group devs                            # devs:x:<GID>:atrocity,deploy
sudo passwd -S deploy                        # L: --disabled-password = locked from day one
sudo mkdir -p /srv/projects
sudo chown root:devs /srv/projects
sudo chmod 2775 /srv/projects
ls -ld /srv/projects                         # drwxrwsr-x root devs
```

| Command | What it does |
|---|---|
| `sudo chown <user> <file>` | Change the owner. Only root can. |
| `sudo chown <user>:<group> <file>` | Change owner and group |
| `sudo chown :<group> <file>` / `chgrp <group> <file>` | Change the group only. Without sudo, only to a group I'm in. |
| `chown -R` | Recursive. Double-check the path first. |

The `s` in `drwxrwsr-x` is the setgid bit (the `2` in `2775`). On a folder, every new file inside gets the folder's group (`devs`) instead of the creator's own group. Without it, my files would belong to group `atrocity` and `deploy` couldn't edit them. New subfolders inherit the bit too.

The other special bits:

| Bit | Number | Seen as | Effect | Example |
|---|---|---|---|---|
| setuid | `4` | `rws` in user | A program runs as its owner, not as whoever starts it | `ls -l /usr/bin/passwd`: changing my password writes to root-only `/etc/shadow` |
| setgid | `2` | `rws` in group | On a folder: new files get the folder's group | `/srv/projects` |
| sticky | `1` | `t` at the end | In a shared folder, only a file's owner can delete it | `ls -ld /tmp` = `drwxrwxrwt` |

Test it:

```bash
id                                                   # no devs yet: group changes need a new login
touch /srv/projects/from-atrocity.txt                # Permission denied (I only get the "others" bits)
exit                                                 # log out, then log back in
id                                                   # devs is listed now
touch /srv/projects/from-atrocity.txt                # works
sudo -u deploy touch /srv/projects/from-deploy.txt
sudo -u guest touch /srv/projects/from-guest.txt     # Permission denied: guest isn't in devs
ls -l /srv/projects                                  # both files: group devs, thanks to setgid
echo "edit" >> /srv/projects/from-deploy.txt         # can I edit deploy's file?
```

- If `from-deploy.txt` shows `-rw-rw-r--`, the group can write, so my edit works.
- If it shows `-rw-r--r--`, my edit fails. setgid fixed the group, but deploy's umask (`0022`) removed group write. Fix this file with `sudo chmod g+w /srv/projects/from-deploy.txt`. Long term: the deploy job runs with `umask 0002`, or its systemd unit gets `UMask=0002`.
- `sudo -u deploy rm /srv/projects/from-atrocity.txt` would work: the folder is group-writable. To let only owners delete their own files, add the sticky bit: `sudo chmod +t /srv/projects` (becomes `3775`, `drwxrwsr-t`).

Clean up the practice user, keep the real setup:

```bash
sudo deluser --remove-home guest
id guest                              # no such user
rm /srv/projects/from-*.txt           # if denied: sudo rm
```

Keep `deploy`, `devs` and `/srv/projects`. They're used again in Phase 3 (app code) and Phase 6 (deployments). `~/practice` can stay or go (`rm -r ~/practice`).

My Part 4 results (Nov 29):

```text
groups=...,1002(devs)                        <- after logging in again
-rw-rw-r-- 1 atrocity devs 0 Nov 29 18:51 from-atrocity.txt
-rw-r--r-- 1 deploy   devs 0 Nov 29 18:52 from-deploy.txt
touch: cannot touch '/srv/projects/from-guest.txt': Permission denied
-bash: /srv/projects/from-deploy.txt: Permission denied     <- my echo >> edit
rm: remove write-protected regular empty file '/srv/projects/from-deploy.txt'? yes
id: 'guest': no such user
```

| Check | Result | Why |
|---|---|---|
| Group on both files | `devs` | setgid (`s`) on the folder worked |
| My file | `rw-rw-r--` | My umask `0002` keeps group write |
| deploy's file | `rw-r--r--` | `sudo -u` ran `touch` with umask `0022` (sudo's default for the commands it runs), so no group write |
| Edit deploy's file | Denied | Group `devs` only has `r` on it |
| guest | Denied | Not in `devs`, so only the "others" bits (`r-x`) apply to the folder |
| `rm` deploy's file | Asked "write-protected?", then deleted | `rm` warns when the file itself isn't writable for me, but deleting only needs `w` on the folder, which `devs` has. The sticky bit (`chmod +t`) would stop this. |

Lesson: setgid fixes the group, umask decides whether the group can write. A shared folder needs both right.

Fixes for group write, from smallest to most robust:

| Fix | How | Covers |
|---|---|---|
| One file | `sudo chmod g+w /srv/projects/<file>` | That file only |
| One process | `umask 0002` at the top of the deploy script, or `UMask=0002` in its systemd unit | Everything that process creates |
| The folder (default ACL) | `sudo setfacl -d -m g:devs:rwx /srv/projects` | Every new file and folder inside, whoever creates it, whatever their umask |

Default ACL (optional extra):

ACL = Access Control List: extra permission entries on top of the normal user/group/others. A default ACL on a folder is inherited by everything created inside it, and it replaces the umask there.

```bash
getfacl --version                                  # if "command not found": sudo apt install acl
sudo setfacl -d -m g:devs:rwx /srv/projects        # -d = default (inherited), -m = modify, g:devs:rwx = group devs gets rwx
getfacl /srv/projects                              # "default:group:devs:rwx" lines
sudo -u deploy touch /srv/projects/test.txt
ls -l /srv/projects/test.txt                       # -rw-rw-r--+ : the + means "has an ACL"
getfacl /srv/projects/test.txt
echo "edit" >> /srv/projects/test.txt              # works now
rm /srv/projects/test.txt
```

- New files still get no `x`: `touch` asks for `666`, and the ACL can only allow what the program asked for.
- Undo: `sudo setfacl -k /srv/projects` (`-k` = remove the default ACL).

Part 4 done. Assignment 4 done.

### Assignment 5: Removing packages

Goal: uninstall software cleanly, know what each kind of removal leaves behind, and never let apt take more than I meant.

#### The four levels

| Command | Program files | Config in `/etc` | Its dependencies | Downloaded `.deb` files |
|---|---|---|---|---|
| `sudo apt remove <pkg>` | Removed | Kept | Kept (now "no longer required") | Kept |
| `sudo apt purge <pkg>` | Removed | Removed | Kept | Kept |
| `sudo apt autoremove` | | | Removes dependencies nothing needs anymore | |
| `sudo apt clean` / `autoclean` | | | | Deletes all / only outdated ones from `/var/cache/apt/archives/` |

- `remove` keeps config so a later reinstall picks up where I left off.
- `purge` = remove + delete the package's config files. It never touches my home folder. Data in `/var/lib/<pkg>/` usually stays too, but some packages delete it in their purge step. Back up first before purging something that holds data, like a database.
- `sudo apt purge --autoremove <pkg>` = purge plus clean up its leftover dependencies, in one go.

#### Manual vs automatic

apt remembers why each package is installed:
- manual: I asked for it (`apt install mc`).
- automatic: it came in as a dependency of something else.

When nothing manual needs an automatic package anymore, it becomes "no longer required", and `autoremove` offers to delete it.

| Command | What it does |
|---|---|
| `apt-mark showmanual` | Packages I (or the installer) asked for |
| `apt-mark showauto <pkg>` | Prints the name if it was installed automatically |
| `sudo apt-mark manual <pkg>` | Mark as manual, so autoremove never takes it |
| `sudo apt-mark auto <pkg>` | Mark as automatic |
| `sudo apt-mark hold <pkg>` | Freeze it: no upgrades until `unhold`. `apt-mark showhold` lists holds. |

#### Package states in `dpkg -l`

```text
ii  mc   ...   installed
rc  mc   ...   removed, config files remain
```

- First letter = what I asked for: `i` install, `r` remove, `p` purge, `h` hold.
- Second letter = what's actually there: `i` installed, `c` only config files left, `n` not installed.

#### Look before you remove

| Command | What it does |
|---|---|
| `apt install -s <pkg>` / `apt remove -s <pkg>` | Simulate (`-s`): print what would happen, change nothing. No `sudo` needed. `Inst` = would install, `Remv` = would remove. |
| `apt show <pkg>` | Description, size, `Depends`, `Recommends` |
| `apt-cache rdepends --installed <pkg>` | Reverse dependencies: installed packages that need this one |
| `dpkg -l <pkg>` | State of a package (`ii`, `rc`, ...) |
| `dpkg -L <pkg>` | Every file the package installed |
| `dpkg -S <path>` | Which package a file belongs to, e.g. `dpkg -S /usr/bin/ls` |
| `dpkg --audit` | Packages left half-installed or half-configured, e.g. by an update cut off by a power cut. No output = all fine. If it lists some: `sudo dpkg --configure -a` finishes them. |
| `apt list '~c'` | All packages in `rc` state (removed, config left). `~c` is an apt pattern. |
| `apt list '~g'` | "Garbage": what `autoremove` would take right now |
| `sudo apt purge '~c'` | Purge every `rc` leftover at once |

The trap: meta-packages.
- A meta-package has no programs of its own, only a list of dependencies. `ubuntu-server` is one: it pulls in `htop`, `tmux`, `vim`, `lvm2` and more.
- Removing one of its dependencies forces apt to remove `ubuntu-server` too. Then everything it pulled in turns "no longer required", and the next `autoremove` offers to delete a big part of the system.
- Rule: if a `Remv` list or a "will be REMOVED" list contains `ubuntu-server` (or anything I didn't expect), answer `n`.
- Example from my own notes: `apt purge dracut-network` would remove `ubuntu-server`.
- `Do you want to continue? [Y/n]`: the capital `Y` is the default, so a plain `Enter` means yes. Read the list first.

#### Practice: `mc` (Midnight Commander)

`mc` is a two-panel file manager for the terminal. Small, harmless, and it has config files in `/etc/mc/` and a few dependencies, so it shows every level of removal.

1. Look first:

```bash
apt show mc
apt install -s mc                 # Inst lines = what would come in. Note the names.
```

2. Install and inspect:

```bash
sudo apt install mc
apt-mark showmanual | grep -x mc  # mc: manual (-x = whole line must match)
apt-mark showauto mc-data         # mc-data: automatic
dpkg -l mc mc-data                # ii for both
dpkg -L mc | wc -l                # how many files it installed
dpkg -L mc | grep ^/etc           # its config files
dpkg -S /usr/bin/mc               # mc: /usr/bin/mc
dpkg -S /usr/bin/ls               # coreutils: /usr/bin/ls
mc                                # try it: Tab switches panels, arrows move, F10 quits
```

3. Remove, and see what stays:

```bash
sudo apt remove mc                # read: "automatically installed and are no longer required: ..."
dpkg -l mc                        # rc
which mc                          # nothing: the program is gone
ls /etc/mc                        # still there: config kept
apt list '~c'                     # mc is listed
apt list '~g'                     # its leftover dependencies
```

4. Clean up the dependencies, then the config:

```bash
sudo apt autoremove               # read the list, then Y
sudo apt purge mc
dpkg -l mc                        # gone (no rc line)
ls /etc/mc                        # No such file or directory
```

5. History, cache, snaps:

```bash
grep -E "^(Start-Date|Commandline)" /var/log/apt/history.log | tail -n 20
du -sh /var/cache/apt/archives
sudo apt autoclean
snap list
snap list --all
```

- `/var/log/apt/history.log`: every install, remove and upgrade, with the date and the exact command. Older entries are in `history.log.1.gz` etc. (read with `zless` / `zgrep`).
- `/var/cache/apt/archives/`: downloaded `.deb` files. The `apt` command deletes them after installing by default, so this is usually small. `autoclean` deletes only outdated ones, `clean` deletes all.
- Snaps are a separate package system with their own commands: `snap list`, `sudo snap remove <name>`. `snap list --all` shows `disabled` revisions: snap keeps the previous version for rollback. That's why `lsblk` showed two `hwctl` loops (revisions 123 and 131).

#### Getting lost output back from the logs

The Dell's console has no scrollback, but apt and dpkg write everything down.

| Log | What it records |
|---|---|
| `/var/log/apt/history.log` | One block per apt command: date, the exact command, who ran it, and the packages per action (`Install:`, `Remove:`, `Purge:`, `Upgrade:`). Auto-installed dependencies are tagged `automatic`. |
| `/var/log/dpkg.log` | Every state change of every package, one per line: `installed`, `config-files` (= `rc`), `not-installed` |
| `/var/log/apt/term.log` | The full screen output of each apt run |

```bash
tail -n 30 /var/log/apt/history.log                      # the last few apt commands
grep "status.* mc:" /var/log/dpkg.log                    # mc's whole life: installed → config-files → not-installed
grep -A4 "Commandline: apt autoremove" /var/log/apt/history.log | tail -n 5   # the last autoremove and what it removed
```

- `history.log`'s `Install:` line for `apt install mc` = the same packages as the `Inst` lines from `apt install -s mc`.
- `status config-files mc:...` in `dpkg.log` = the moment `mc` was in `rc` state.
- `grep -A4` = the matching line plus the 4 lines after it.
- Simulations (`-s`) aren't logged, because nothing happened. Just run them again: they're harmless.

Never lose output in the first place:
- `script ~/session.log` records everything shown on screen, until `exit`. Read it later with `less ~/session.log`.
- `<command> | tee ~/out.txt` = show it and save it.
- `tmux` has its own scrollback (`Ctrl + b`, then `[`).
- Best fix: SSH from the Acer (Phase 2), where Windows Terminal scrolls and copies.

6. Optional, a real cleanup: the `modemmanager` package (its service is already disabled from Assignment 3).

```bash
apt-cache rdepends --installed modemmanager    # does anything installed need it?
apt remove -s modemmanager                     # simulate: which Remv lines?
```

- Only `Remv modemmanager`: safe. `sudo apt purge --autoremove modemmanager`.
- Anything else, especially `ubuntu-server`: stop, keep it. Disabled is good enough.

Package name ≠ service name. Package names are all lowercase. The service is `ModemManager`, the package is `modemmanager` (modem + manager, two m's in a row). Find the real package name:

```bash
dpkg -S /usr/sbin/ModemManager                        # modemmanager: /usr/sbin/ModemManager
apt list --installed 2>/dev/null | grep -i modem      # search installed packages by part of the name
apt remove -s modem                                   # then Tab: bash completes package names
```

- `2>/dev/null` hides apt's warning about not having a stable CLI when its output is piped.
- Same idea elsewhere: `ssh.service` comes from the package `openssh-server`.

My result (Nov 29):

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.
Remv modemmanager [<version>-1ubuntu...]
```

- Only one `Remv` line, so nothing else depends on it. Safe to purge.
- `[...]` = the version that would be removed.
- The warning isn't an error. apt prints it (on stderr) whenever its output goes into a pipe or a file.

`apt` vs `apt-get`:

| | `apt` | `apt-get` / `apt-cache` |
|---|---|---|
| Made for | People typing | Scripts |
| Output | Colours, progress bar, friendlier wording. May change between versions. | Plain, stable format that scripts can rely on |
| Same actions? | Yes: `install`, `remove`, `purge`, `autoremove`, `update`, `upgrade` | Yes |

- Type `apt` by hand. In scripts (Phase 6 deploy scripts, Dockerfiles in Phase 4) use `apt-get`.
- No warning: `apt-get -s remove modemmanager | grep ^Remv`.
- Scripts add `-y` to answer "yes" automatically (`apt-get install -y nginx`). Never type `-y` by hand for `remove`/`purge`/`autoremove`: it skips the one chance to read the list.

Purge it:

```bash
sudo apt purge --autoremove modemmanager    # read the list before Y
dpkg -l modemmanager                        # no ii / rc line left
systemctl status ModemManager               # Unit ModemManager.service could not be found
apt list '~c'                               # empty = no config leftovers anywhere
```

The autoremove part should only list modem libraries, probably names with `mbim`, `qmi`, `qrtr`, `mm-glib` and maybe `usb-modeswitch` (for USB 3G/4G dongles). Anything unrelated in the list: answer `n`.

My purge (Nov 29):

```text
REMOVING:
  libmbim-utils* libqmi-utils* libtcl8.6* modemmanager* tcl* tcl8.6* usb-modeswitch* usb-modeswitch-data*
Summary:
  Upgrading: 0, Installing: 0, Removing: 8, Not Upgrading: 19
  Freed space: 18.9 MB
...
Processing triggers for man-db / dbus / libc-bin
Purging configuration files for usb-modeswitch ...
Purging configuration files for modemmanager ...
```

| Package | What it was |
|---|---|
| `modemmanager` | The service itself |
| `libmbim-utils`, `libqmi-utils` | Command-line tools for the MBIM and QMI modem protocols |
| `usb-modeswitch`, `usb-modeswitch-data` | Switches USB internet dongles from "fake CD drive" mode into modem mode |
| `tcl`, `tcl8.6`, `libtcl8.6` | The Tcl scripting language. usb-modeswitch's helper script is written in Tcl, so it came in as a dependency of a dependency. |

- `*` after a name = purge: config files go too.
- Two phases: first every package is removed, then only the two that had config files (`usb-modeswitch`, `modemmanager`) get "Purging configuration files".
- Triggers = jobs other packages asked to run after any change: `man-db` rebuilds the manual index, `dbus` reloads its rules (ModemManager had a D-Bus policy), `libc-bin` runs `ldconfig` to refresh the list of shared libraries (a Tcl library was removed).
- `98942` → `98508` files in the package database = 434 files removed.
- Not removed: the modem libraries `libmbim-glib`, `libqmi-glib`, `libmm-glib` (if installed). Probably still needed by `fwupd`, the firmware updater, which can update modem firmware. Check: `dpkg -l | grep -E "mbim|qmi|mm-glib"`, then `apt-cache rdepends --installed <name>`.
- `Not Upgrading: 19`: 19 installed packages have newer versions waiting. Not part of this command. See them with `apt list --upgradable`.

How I got there (two mistakes first):

```text
apt install sudo apt purge --autoremove modemmanager
  -> Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied) ... are you root?
sudo apt install sudo apt purge --autoremove modemmanager
  -> Unable to locate package purge
```

See the troubleshooting log. The run that worked was `sudo apt purge --autoremove modemmanager`. Confirm what actually ran: `grep Commandline /var/log/apt/history.log | tail -n 3`.

### Phase 1 recap

Goal was: be comfortable operating Ubuntu without a graphical interface. Done in 5 assignments.

| Topic | Commands I can use now |
|---|---|
| Machine info | `cat /etc/os-release`, `lscpu`, `free -h`, `lsblk`, `ip addr`, `top`, `htop`, `upower -b` |
| Navigation and files | `cd`, `ls -la`, `pwd`, `find`, `mkdir -p`, `cp -r`, `mv`, `rm -ri`, `rmdir`, `less`, `grep`, `wc -l`, `>`, `>>`, `\|` |
| Storage | `df -h`, `du -sh`, `ncdu`, `mount -o ro`, `umount`, `lvextend -r`, `smartctl`, `/etc/fstab` |
| Permissions | `ls -l`, `stat`, `chmod` (letters and numbers), `chown`, `umask`, setgid, sticky bit, ACLs |
| Users and groups | `id`, `adduser`, `deluser`, `addgroup`, `usermod -aG`, `sudo -iu`, `su -`, `passwd -l/-u/-S` |
| Packages | `apt update/install/remove/purge/autoremove`, `apt -s`, `apt-mark`, `dpkg -l/-L/-S`, apt logs |
| Services and logs | `systemctl start/stop/enable/disable/status/cat`, unit files, `journalctl -u/-b/-p/-f/-k`, `systemd-analyze` |
| Editing | `nano`, `vi` basics, backups before every edit (`cp file file.bak`), `diff` |

Real problems solved along the way:
- Boot ~2 min → ~4 s (Ethernet wait in netplan)
- apt's network wait timing out (dracut's catch-all network file, a known Ubuntu 26.04 bug)
- Half the SSD unused (grew `/` from 57 GB to 115 GB)
- Wi-Fi card AER log spam (diagnosed, hidden from the console)

Changes made to the Dell (so I can rebuild it, or undo them):

| Change | Where | Undo |
|---|---|---|
| `/` grown to the full SSD | LVM `ubuntu-vg/ubuntu-lv` | One-way |
| `enp2s0` removed from netplan | `/etc/netplan/00-installer-config.yaml` (backups `.bak`, `.bak2`) | Restore a backup, `sudo netplan apply` |
| dracut catch-all masked | `/etc/systemd/network/zzzz-dracut-default.network -> /dev/null` | `sudo rm` it, `sudo networkctl reload` |
| ModemManager disabled, then purged | package `modemmanager` + 7 dependencies | `sudo apt install modemmanager` |
| Installed `ncdu`, `smartmontools` | apt | `sudo apt purge <pkg>` |
| User `deploy` (password locked), group `devs` (me + deploy) | `/etc/passwd`, `/etc/group` | `sudo deluser --remove-home deploy`, `sudo delgroup devs` |
| Shared folder | `/srv/projects`, `root:devs`, `2775` | `sudo rm -r /srv/projects` |
| Practice files | `~/practice`, `~/old-disk-files.txt`, `~/old-disk.json` | `rm` |

Habits that stuck:
- Look before acting: `ls` before `rm`, `-s` before `apt remove`, `cat` before editing.
- Back up config files before editing, and apply network changes with `netplan try`.
- Measure instead of guessing: `systemd-analyze`, logs, `networkctl`.
- Read every list apt shows before pressing `Y`.
- Keep secrets out of screenshots and the public repo.

### Login messages (MOTD)

The text shown right after logging in is the MOTD (message of the day). Ubuntu builds it at each login from the scripts in `/etc/update-motd.d/`.

```text
0 updates can be applied immediately.
Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status
3 devices have a firmware upgrade available.
Run fwupdmgr get-upgrades for more information.
```

| Line | Meaning |
|---|---|
| `0 updates can be applied immediately` | All installed packages are up to date |
| `Enable ESM Apps ...` | ESM (Expanded Security Maintenance) is part of Ubuntu Pro. It adds security fixes for the extra "universe" packages and extends support past the normal 5 years. Free for personal use on a few machines. Optional. |
| `3 devices have a firmware upgrade available` | fwupd found newer firmware for 3 parts of the laptop (BIOS, SSD, etc.) on LVFS, the Linux Vendor Firmware Service |

| Command | What it does |
|---|---|
| `ls /etc/update-motd.d/` | The scripts that build the login message |
| `sudo pro status` | Ubuntu Pro / ESM status. Read-only. |
| `fwupdmgr get-devices` | Firmware fwupd can see, with current versions. Read-only. |
| `fwupdmgr get-upgrades` | Which devices have newer firmware, and what changed. Read-only. |

Firmware updates rewrite the BIOS or a device's built-in software. A power cut halfway can leave the device dead. Read `get-upgrades` first, and only update with the charger plugged in. Decide together, not now.

### Kernel messages: the ath10k AER spam

This line keeps printing on the Dell's screen:

```text
ath10k_pci 0000:03:00.0: AER:   Error of this Agent is reported first
```

| Part | Meaning |
|---|---|
| `ath10k_pci` | The kernel driver for the Qualcomm Atheros Wi-Fi card (the card behind `wlp3s0`). |
| `0000:03:00.0` | The card's PCI address: bus `03`, slot `00`, function `0`. Same numbers as `p3s0` in `wlp3s0`. |
| `AER` | Advanced Error Reporting. PCIe (the fast link between the card and the motherboard) checks every packet and reports damaged ones. |
| `Error of this Agent is reported first` | Two devices reported an error at the same moment (usually the card and the motherboard port it sits in). This one came first. |

The full report is 4–5 lines. The screen probably shows only this one because it's logged at `err` priority, and the rest at `warn`, which the console hides. Every line is in the kernel log.

The `severity=` line decides how worried to be:
- `Correctable` (older kernels say `Corrected`): the hardware spotted a damaged packet and resent it. Nothing lost. Common on this card, usually triggered by ASPM (Active State Power Management: the link dozes off and wakes up many times a second to save power). Harmless, but it floods the log and buries real errors.
- `Uncorrectable (Non-Fatal)` / `Fatal`: data was lost or the card needs a reset. Expect Wi-Fi drops.

| Command | What it does |
|---|---|
| `sudo dmesg` | The kernel's message buffer: hardware and driver messages since boot. Ubuntu needs `sudo` for it. |
| `sudo dmesg -T` | Same, with real clock times instead of seconds since boot. |
| `sudo dmesg -l err,warn` | Only `err` and `warn` priority lines (`-l` = level). |
| `sudo dmesg -n 3` | The screen only shows messages more serious than `err`. Stops the spam on screen, the log still gets everything. Resets at reboot. |
| `journalctl -k -b` | Kernel messages (`-k`) from this boot (`-b`), read from the saved journal. `-b -1` = the previous boot. |
| `grep -E "aer\|ath10k"` | `-E` = extended patterns, so `\|` means OR. |
| `grep -c "AER"` | Count matching lines instead of printing them. |
| `grep -A 3 "severity"` | Print each match plus 3 lines After it (`-B` = Before, `-C` = both). Good for multi-line reports. |
| `lspci` | List PCI devices: Wi-Fi, Ethernet, graphics, USB controllers. |
| `lspci -nn -s 03:00.0` | One device (`-s` = slot), with its `[vendor:device]` ID numbers. |
| `sudo lspci -vv -s 03:00.0` | Very verbose details. The `LnkCtl: ASPM ...` line shows whether link power saving is on. |
| `cat /sys/module/pcie_aspm/parameters/policy` | The ASPM policy. The one in `[brackets]` is active. |
| `cat /proc/cmdline` | The boot options (kernel parameters) the running kernel started with. |
| `sudo update-grub` | Rebuild GRUB's boot menu from `/etc/default/grub`. Needed after every edit to that file. |
| `journalctl --list-boots` | Every boot the journal remembers. `IDX` 0 = this boot, -1 = the one before, and so on. `-b`, `-b 0` and `-b -0` all mean this boot. |
| `journalctl -k -b -3 \| grep -c "AER"` | Count AER lines in an older boot (here 3 boots ago). Proves whether a problem existed before a change. |

The number in brackets, like `[ 430.745498]`, is seconds since boot (430 s ≈ 7 minutes). Gaps between lines show how often it repeats.

Is it caused by my netplan edit? No. Netplan works at the network-config layer (IP addresses, Wi-Fi login). AER happens two layers below, on the PCIe wire between the Wi-Fi card and the motherboard. The edit was also on Ethernet `enp2s0`, while the errors come from the Wi-Fi card at `03:00.0`. Proof from the logs: count AER lines in a boot from before the edit with `journalctl --list-boots`, then `journalctl -k -b -N | grep -c "AER"` (N = that boot's IDX number).

#### Step 1: Diagnose

```bash
sudo dmesg -T | grep -i -E "aer|ath10k" | tail -n 15
journalctl -k -b | grep -c "AER"
lspci -nn -s 03:00.0
sudo lspci -vv -s 03:00.0 | grep -i aspm
cat /sys/module/pcie_aspm/parameters/policy
```

Look for: `severity=`, how many AER lines this boot, the exact card model, and `ASPM ... Enabled` or `Disabled`. If the error shows a different address than `03:00.0`, use that one.

#### Step 2: Test the ASPM theory live (no reboot)

```bash
journalctl -k -b | grep -c "AER"                                   # note the number
echo performance | sudo tee /sys/module/pcie_aspm/parameters/policy
# wait ~5 minutes, then count again. Stopped growing = ASPM was the cause.
journalctl -k -b | grep -c "AER"
echo default | sudo tee /sys/module/pcie_aspm/parameters/policy    # undo
```

- `performance` = ASPM off on every PCIe link. Slightly more power, no doze/wake glitches.
- `sudo echo performance > file` fails: the `>` is handled by my own shell, which isn't root. `sudo tee file` writes the file as root.
- `Operation not permitted` = the BIOS keeps ASPM control for itself, so Linux can't change it. Go to option B.

#### Step 3: Make it permanent with a boot option

- Option A (Step 2 worked): `pcie_aspm.policy=performance`. Fixes the cause.
- Option B (it didn't): `pci=noaer`. Turns off AER reporting. The hardware still corrects the errors, but real PCIe errors are hidden too.

```bash
sudo cp /etc/default/grub /etc/default/grub.bak
sudo nano /etc/default/grub
#   GRUB_CMDLINE_LINUX_DEFAULT=""  ->  GRUB_CMDLINE_LINUX_DEFAULT="pcie_aspm.policy=performance"
#   keep anything already inside the quotes, separate options with a space
sudo update-grub
sudo reboot
cat /proc/cmdline                      # the new option should be listed
journalctl -k -b | grep -c "AER"       # 0, or no longer growing
```

Undo: `sudo cp /etc/default/grub.bak /etc/default/grub`, `sudo update-grub`, `sudo reboot`.

---

## Phase 2: Networking and SSH

Not started. Things already found that we'll handle here:

- [ ] Install the SSH server (`ssh.socket` not found = not installed: `sudo apt install openssh-server`), then log in from the Acer: `ssh atrocity@192.168.1.8`
- [ ] Give the Dell a fixed IP: reserve `192.168.1.8` for its Wi-Fi MAC address in the router (DHCP reservation)
- [ ] Stop the laptop sleeping when the lid closes. By default `systemd-logind` suspends on lid close, which takes the server offline. Until then, keep the lid open.
### Lesson 1: Networking basics and the first SSH login

#### Definitions

| Term | Definition |
|---|---|
| Network / LAN | Devices that can talk to each other directly. LAN = Local Area Network: my home Wi-Fi. |
| Router | The box that joins my LAN to the internet. Also hands out IP addresses (DHCP) and does NAT. |
| IP address | A device's address on a network. IPv4 looks like `192.168.1.8`. |
| Subnet, `/24` | Which addresses are "local". `/24` = the first three numbers are the network (`192.168.1.x`), so up to 254 devices. Same as mask `255.255.255.0`. |
| Gateway | Where a device sends traffic for anything outside the LAN: the router, `192.168.1.1`. |
| DHCP | The router lends each device an IP for a while (the lease). It can hand out a different one later. |
| Private IP | Ranges reserved for LANs: `192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`. Not reachable from the internet. |
| Public IP | The one address the internet sees, given to the router by the ISP. |
| NAT | Network Address Translation: the router lets all LAN devices share its one public IP. |
| MAC address / ARP | MAC = the network card's hardware ID. ARP = how a device asks the LAN "who has 192.168.1.8?" and learns the MAC to send to. |
| Port | A numbered door on a machine. One IP, many services, each listening on its own port (0–65535). |
| TCP / UDP | TCP = reliable, ordered, connection first (SSH, HTTP). UDP = fire-and-forget, faster, no guarantees (DNS lookups, video calls). |
| Client / server | Client starts the conversation (the Acer's `ssh`). Server listens and answers (the Dell's `sshd`). |
| SSH | Secure Shell: an encrypted remote terminal on TCP port 22. Also copies files (`scp`, `sftp`) and runs single commands. |

My home network:

```text
               Internet
                   |
        [Router 192.168.1.1]      gateway, DHCP server, NAT (public IP from the ISP)
                   |
        Wi-Fi LAN 192.168.1.0/24
            |                |
   Acer 192.168.1.4     Dell 192.168.1.8 (DHCP, moves: .8 → .11 → .8)
   ssh (client)         sshd (server), TCP port 22
```

Common ports:

| Port | Protocol | Used by |
|---|---|---|
| 22 | TCP | SSH |
| 53 | UDP (and TCP) | DNS |
| 80 / 443 | TCP | HTTP / HTTPS |
| 3000 | TCP | Node.js dev servers (convention) |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 27017 | TCP | MongoDB |

#### Step 0: Can the Acer reach the Dell?

Checked from the Acer (Kiro, Nov 29). The Dell didn't answer:

```text
Acer: IPv4 192.168.1.4, mask 255.255.255.0, gateway 192.168.1.1
ping 192.168.1.8  ->  Reply from 192.168.1.4: Destination host unreachable.
arp -a            ->  no entry for 192.168.1.8
```

- `Reply from 192.168.1.4: Destination host unreachable` = the Acer asked the LAN "who has 192.168.1.8?" (ARP) and nobody answered. It's the Acer reporting, not the Dell.
- Compare: `Request timed out` = something may exist, but the reply never came back (often a firewall).
- Likely causes: the Dell is off or asleep (closing the lid suspends it), its DHCP address changed, or the router blocks Wi-Fi devices from talking to each other ("AP/client isolation").

On the Dell:

```bash
hostname -I                  # current IP. Not 192.168.1.8 anymore? DHCP gave it a new one.
ip route                     # "default via 192.168.1.1 dev wlp3s0" = the gateway
ping -c 4 192.168.1.1        # can the Dell reach the router? (-c 4 = 4 pings, then stop)
ping -c 4 192.168.1.4        # the Acer. May time out: Windows' firewall blocks ping by default.
```

On the Acer (PowerShell):

```powershell
ipconfig                     # the Acer's own IP and gateway
ping 192.168.1.8             # use the Dell's current IP
arp -a                       # after a successful ping, the Dell's IP is listed
```

#### Finding the Dell's IP when SSH times out

`ssh: connect to host ... port 22: Connection timed out` = nothing answered at that address. The usual reasons: the Dell got a new IP from DHCP, it's asleep or off, or the Acer isn't on the home Wi-Fi. See doubt #20 in [linux-doubts.md](linux-doubts.md).

Easiest, if I can get to the Dell's screen:

```bash
hostname -I                  # first address = the current LAN IP
```

From the Acer, without touching the Dell:

```bash
ipconfig                     # is the Acer on 192.168.1.x? If not, it's on another network (office, hotspot)
```

```bash
# Git Bash: ping every address once, all at the same time, then read the ARP table
for i in $(seq 1 254); do (ping -n 1 -w 300 192.168.1.$i > /dev/null 2>&1 &); done; sleep 8
arp -a | grep -i "10-5b-ad"  # the Dell's Wi-Fi MAC starts with 10:5b:ad (Windows writes it with dashes)
```

```powershell
ping 192.168.1.8                           # TTL=64 in the reply = Linux. Windows replies with TTL=128.
Test-NetConnection 192.168.1.8 -Port 22    # TcpTestSucceeded : True = an SSH server is listening there
```

- The `for` loop: `seq 1 254` = the numbers 1 to 254. Each `ping` runs in the background (`&`), so all 254 finish in about a second instead of minutes. `> /dev/null 2>&1` hides their output. `sleep 8` waits for the stragglers.
- Why ping first: `arp -a` only lists devices the Acer has talked to recently. The pings make every device on the LAN answer, so they all land in the ARP table.
- The MAC is the reliable clue. IPs move, but the Wi-Fi card's MAC stays the same. (Phones often use random MACs per network, so they look different.)
- No commands: the router's admin page (`http://192.168.1.1`) lists connected devices with name, IP and MAC.

Then point `~/.ssh/config` at the new IP: edit the `HostName` line (`notepad $env:USERPROFILE\.ssh\config` in PowerShell). The first login to a new IP asks to confirm the fingerprint again, because `known_hosts` stores keys by address. Same `SHA256:uKb8...rXWE` = same Dell, type `yes`. ssh may also say `This host key is known by the following other names/addresses: ... 192.168.1.11`, which confirms it.

The real fix is a DHCP reservation in the router, so the Dell always gets the same IP (Lesson 3).

#### Step 1: Install the SSH server (Dell)

```bash
sudo apt update
sudo apt install openssh-server
systemctl status ssh.socket          # active (listening)
systemctl status ssh                 # inactive until someone connects: socket activation
sudo ss -tlnp | grep ':22'           # who is listening on port 22
sudo ufw status                      # "inactive" = no firewall in the way (yet)
ls /etc/ssh/
```

- Socket activation: systemd itself listens on port 22 (`ssh.socket`) and starts `sshd` only when a connection arrives. That's why `ss` shows the process as `systemd`, not `sshd`.
- `ss -tlnp`: `-t` TCP, `-l` listening only, `-n` numbers instead of names, `-p` which process (needs `sudo`).
- Local address column: `0.0.0.0:22` = every IPv4 address on this machine, `[::]:22` = every IPv6 address, `127.0.0.1:22` would mean "only from this machine itself".
- `/etc/ssh/sshd_config` = the server's settings (`sshd_config.d/` for drop-ins, read first). `ssh_host_*_key` = the server's private identity keys, created at install, root-only. `ssh_host_*_key.pub` = the public halves.

#### Step 2: Note the server's fingerprint (Dell)

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Prints `256 SHA256:<fingerprint> root@atrocity-old-dell (ED25519)`. The fingerprint is a short summary of the server's public host key. Note the first and last few characters.

#### Step 3: First login (Acer)

In PowerShell or Windows Terminal (the OpenSSH client is built into Windows, in `C:\Windows\System32\OpenSSH\`. `ssh -V` shows its version, `Get-Command ssh` shows which `ssh` runs. Git for Windows ships a second, separate `ssh` for Git Bash. Both use the same `C:\Users\ACER\.ssh` folder):

```powershell
ssh atrocity@192.168.1.8
```

First time only:

```text
The authenticity of host '192.168.1.8 (192.168.1.8)' can't be established.
ED25519 key fingerprint is SHA256:<fingerprint>.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

- Compare the fingerprint with Step 2. Same = it really is my Dell. Type `yes`.
- The key is saved in `C:\Users\ACER\.ssh\known_hosts`. From then on, ssh checks it at every login.
- Why check: a machine pretending to be the Dell (a man-in-the-middle) would have a different key. If the key ever changes, ssh refuses with `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`. Legit reason (Dell reinstalled): `ssh-keygen -R 192.168.1.8` on the Acer removes the old entry.
- Then the Dell password (invisible as I type). The prompt becomes `atrocity@atrocity-old-dell:~$`, inside the Acer's window.

In Windows Terminal: select text with the mouse to copy (`Ctrl + C` while selected, or right-click), paste with `Ctrl + V` or right-click. The window scrolls back.

#### Step 4: Look at the session from the Dell's side (inside SSH)

```bash
w                                     # sessions: tty1 = the Dell's own screen, pts/0 = my SSH session, with FROM and WHAT
loginctl list-sessions                # systemd-logind's list of sessions, the modern source of truth
echo $SSH_CONNECTION                  # client IP, client port, server IP, server port
journalctl -u ssh -n 10 --no-pager    # "Accepted password for atrocity from 192.168.1.4 port <n> ssh2"
```

- `who` is unreliable on Ubuntu 26.04: it shows user IDs instead of names and can miss SSH sessions. Ubuntu dropped the old `utmp` login file (it can't store dates after 2038), and `who`/`users`/`last` read that file. Use `w` and `loginctl` instead. For login history, if `last` shows nothing, try `wtmpdb last`.

- A TCP connection = 4 numbers: client IP + client port, server IP + server port. The server port is fixed (22). The client picks a random high port (an ephemeral port), different for every connection.
- `pts` = pseudo-terminal: a terminal that exists in software, used by SSH sessions.

Leaving: `exit` (or `Ctrl + D`). Frozen session (Wi-Fi dropped): press `Enter`, then `~`, then `.` to make the Acer's ssh give up.

#### Step 5 (optional): One command, no login

```powershell
ssh atrocity@192.168.1.8 "uptime"
ssh atrocity@192.168.1.8 "df -h /" > dell-disk.txt
```

The command runs on the Dell, the output arrives on the Acer. The second one saves it to a file on the Acer.

Security for now: SSH accepts any device on my home Wi-Fi that knows my password. Fine on a home LAN for this lesson. Lesson 2 replaces passwords with keys, Lesson 5 adds the firewall. Never forward port 22 on the router to the internet.

#### My Lesson 1 results (Nov 30)

Step 0: the Dell had a new IP.

```text
hostname -I  ->  192.168.1.11 <public IPv6>
ip route
default via 192.168.1.1 dev wlp3s0 proto dhcp src 192.168.1.11 metric 600
192.168.1.0/24 dev wlp3s0 proto kernel scope link src 192.168.1.11 metric 600
192.168.1.1 dev wlp3s0 proto dhcp scope link src 192.168.1.11 metric 600
ping -c 4 192.168.1.1  ->  4 received, 0% packet loss, ~4.5 ms average
```

- DHCP moved the Dell from `.8` to `.11`. That's why the Acer's ping found nobody at `.8`. Fixed for good in Lesson 3 (DHCP reservation).

Reading `ip route` (the routing table: where each packet goes):

| Route | Meaning |
|---|---|
| `default via 192.168.1.1 dev wlp3s0` | Anything not covered by another route goes to the router, over Wi-Fi. This is the way to the internet. |
| `proto dhcp` | Learned from the router's DHCP reply |
| `src 192.168.1.11` | The address the Dell sends from |
| `metric 600` | Priority when two routes compete, lower wins. Netplan gives Wi-Fi 600 and Ethernet 100, so a cable would be preferred. |
| `192.168.1.0/24 ... proto kernel scope link` | The LAN itself: reachable directly, no gateway needed. Added by the kernel when the IP was assigned. |
| `192.168.1.1 ... scope link` | A direct route to the router, from DHCP |

Reading `ping`:
- `icmp_seq=1..4`: ping uses ICMP, a control protocol beside TCP and UDP. Each reply is numbered, so gaps = lost packets.
- `ttl=64`: Time To Live. Each router a packet passes lowers it by 1, and it's dropped at 0 (stops packets looping forever). 64 is the usual starting value on Linux, so the router answered with 0 hops in between.
- `time=3.6–6.2 ms`: round trip over Wi-Fi. Wired would be under 1 ms.
- `rtt min/avg/max/mdev`: round-trip time summary. `mdev` = how much it varies (jitter).

Step 1: `openssh-server` was already installed (`already the newest version`).

```text
ssh.socket - OpenBSD Secure Shell server socket
   Loaded: loaded (/usr/lib/systemd/system/ssh.socket; enabled; preset: enabled)
   Active: active (listening) since Mon 2026-11-30 17:24:12 UTC
 Triggers: ssh.service
   Listen: 0.0.0.0:22 (Stream)
           [::]:22 (Stream)
```

- `enabled` + `active (listening)` since boot. `Listen: 0.0.0.0:22` and `[::]:22` = every IPv4 and IPv6 address. `Stream` = TCP.
- `Triggers: ssh.service` = the socket starts the service on the first connection. The journal proves it: `Starting ssh.service` at 20:48:58, then `Accepted password` at 20:49:23.

Step 2: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub.` failed with `No such file or directory`: a dot after `.pub` became part of the file name. Redo without it, and compare with what the Acer showed (`SHA256:uKb8...rXWE`). The Acer also prints what it saved: `ssh-keygen -lF 192.168.1.11` in PowerShell.

Step 3: first login worked.

```text
PS C:\Users\ACER> ssh atrocity@192.168.1.11
>>
The authenticity of host '192.168.1.11 (192.168.1.11)' can't be established.
ED25519 key fingerprint is SHA256:uKb8...rXWE.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.1.11' (ED25519) to the list of known hosts.
```

- `>>` = PowerShell's "continue the line" prompt: it thought the command was unfinished (usually a stray quote, `|` or backtick at the end of a pasted line). The next `Enter` ran it.
- The login banner is the same MOTD as on the console, plus a system summary: `/` 6.4% of 114 GB used, memory 5%, 61 °C, 184 processes. And `19 updates can be applied immediately. 18 of these updates are standard security updates.`

Step 4:

```text
echo $SSH_CONNECTION  ->  192.168.1.4 53500 192.168.1.11 22
sshd-session[4213]: Accepted password for atrocity from 192.168.1.4 port 53500 ssh2
who  ->  1000 seat0 ... / 1000 tty1 ...      (UIDs instead of names, SSH session missing)
```

- `192.168.1.4 53500` = the Acer and the random port it picked. `192.168.1.11 22` = the Dell and SSH's port. The journal's `port 53500` matches.
- `sshd-session`: since OpenSSH 10, each login is handled by a separate `sshd-session` process, while `sshd` only listens.
- `who`: see the note in Step 4 above. Use `w` and `loginctl list-sessions`.

Next: install the 19 updates (now easy to read over SSH), then Lesson 2.

```bash
apt list --upgradable
sudo apt update
sudo apt upgrade                       # read the list, Y
ls /var/run/reboot-required 2>/dev/null && cat /var/run/reboot-required.pkgs
```

- The last line prints which packages need a reboot (usually a new kernel), or nothing if none do. `&&` = only show the list if the file exists.
- A reboot over SSH ends the session. Reconnect after ~30 s.

### Lesson 2: SSH keys

Goal: log in with a key instead of a password, give the Dell a short name (`ssh dell`), then switch password logins off.

#### Definitions

| Term | Definition |
|---|---|
| Public-key cryptography | Keys come in pairs. What one key signs, only its partner can verify. One half can be public, the other must stay secret. |
| Private key | The secret half. Stays on the Acer, never copied, never pasted, never committed to git. `id_ed25519_dell` |
| Public key | The shareable half, one line of text. Goes to every server I want to log in to. `id_ed25519_dell.pub` |
| Passphrase | A password that encrypts the private key on disk. A stolen key file is useless without it. Typed on the Acer only, never sent anywhere. |
| `authorized_keys` | `~/.ssh/authorized_keys` on the server: the public keys allowed to log in as that user, one per line |
| `known_hosts` | `~/.ssh/known_hosts` on the client: the host keys of servers I've already trusted |
| Host key / user key | The host key proves the server is the real Dell. The user key proves I'm really me. Two directions, two key pairs. |
| ssh-agent | A background program that holds unlocked keys in memory, so the passphrase is typed once, not every login |
| Ed25519 | The modern key type: short, fast, secure. RSA still works but needs 3072+ bits. Use Ed25519. |
| Fingerprint | A short hash of a public key (`SHA256:...`), for comparing keys by eye |

How a key login works:

1. The Acer says: "log me in as atrocity, with this public key".
2. The Dell looks for that public key in `/home/atrocity/.ssh/authorized_keys`.
3. The Dell asks the Acer to sign data that's unique to this one session.
4. The Acer signs it with the private key (unlocked by the passphrase or the agent).
5. The Dell checks the signature with the public key. Match = logged in.

The private key never crosses the network, and the signature is useless for any other session. Nothing a server or an eavesdropper sees can be reused. Bots on the internet guess passwords on port 22 all day. Against a key, guessing is hopeless.

The two directions:

| | Proves | Private half lives on | Public half saved in |
|---|---|---|---|
| Host key | "This is really the Dell" | Dell, `/etc/ssh/ssh_host_ed25519_key` | Acer, `known_hosts` (added when I typed `yes`) |
| User key | "This is really atrocity on the Acer" | Acer, `~/.ssh/id_ed25519_dell` | Dell, `~/.ssh/authorized_keys` |

#### What's already on the Acer

Checked from Kiro (Dec 1, read-only, file names only):

```text
C:\Users\ACER\.ssh
  id_ed25519        Jan 5 2026   existing private key (probably GitHub or another server)
  id_ed25519.pub    Jan 5 2026
  known_hosts       now includes the Dell (192.168.1.11)
  known_hosts.old   previous version, kept by ssh when it rewrites the file
ssh-agent service: Stopped, StartType Disabled (the Windows default)
```

So: don't overwrite `id_ed25519`. A plain `ssh-keygen` offers to replace it, and whatever uses it would stop working. Make a separate key for the Dell with `-f`.

#### Step 1: Create a key for the Dell (Acer, PowerShell)

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_dell -C "acer-to-dell"
```

- `-t ed25519`: key type. `-f`: file name, so the existing `id_ed25519` is untouched. `-C`: a label stored in the `.pub` file, so I can tell keys apart later in `authorized_keys`.
- These commands are PowerShell. The prompt shows which shell is open: `PS C:\Users\ACER>` = PowerShell, `C:\Users\ACER>` = Command Prompt (cmd), `$` = bash. Each writes "my home folder" differently:

| Shell | Home folder | Example |
|---|---|---|
| PowerShell | `$env:USERPROFILE` | `$env:USERPROFILE\.ssh\id_ed25519_dell` |
| cmd | `%USERPROFILE%` | `%USERPROFILE%\.ssh\id_ed25519_dell` |
| bash (Dell, Git Bash) | `~` or `$HOME` | `~/.ssh/id_ed25519_dell` |
| Any of them | the full path | `C:\Users\ACER\.ssh\id_ed25519_dell` |

- `USERPROFILE` is the variable's name, not a placeholder: its value is `C:\Users\ACER`. Check: `echo $env:USERPROFILE` (PowerShell) or `echo %USERPROFILE%` (cmd).
- Environment variable = a named value the system hands to every program (`USERPROFILE`, `PATH`, `HOME`). One that doesn't exist is silently empty, so a typo in the name breaks the path without any warning. List them: `Get-ChildItem env:` (PowerShell), `set` (cmd), `env` (Linux). Phase 3 uses them for app settings (`PORT`, `DATABASE_URL`).

Opening PowerShell on the Acer:
- `Win + X`, then "Terminal" (or "Windows PowerShell"). Or Start menu, type `powershell`, Enter.
- Already in cmd? Type `powershell` and press Enter. The prompt changes to `PS ...>` in the same window. `exit` goes back to cmd.
- "Run as administrator" opens in `C:\Windows\System32`. Admin is only needed for the ssh-agent setup (Step 4). Use a normal window for everything else.

Moving around on Windows (same idea as Linux):

| Task | cmd | PowerShell | Linux |
|---|---|---|---|
| Go to a folder | `cd C:\Users\ACER\.ssh` | `cd $env:USERPROFILE\.ssh` | `cd ~/.ssh` |
| Go home | `cd %USERPROFILE%` | `cd ~` | `cd ~` |
| Where am I | `cd` (no argument) | `pwd` | `pwd` |
| List files | `dir` | `ls` or `dir` | `ls` |
| Show a file | `type file` | `cat file` or `type file` | `cat file` |

A folder path on its own isn't a command. Typing `C:\Users\ACER\.ssh` gives `'C:\Users\ACER\.ssh' is not recognized as an internal or external command`. Put `cd` in front to go there, or just use the full path inside a command.

My key: first made Dec 3 (`SHA256:I9zc...P0sg`, passphrase forgotten), replaced Dec 8 01:34 by `256 SHA256:cFDpTT/0VBoQc0OzrKdo7v8/HQXvB6pk4kAGk/A0Luk acer-to-dell (ED25519)`, no passphrase. Show it again: `ssh-keygen -lf $env:USERPROFILE\.ssh\id_ed25519_dell.pub`. A fingerprint of a public key isn't secret.

Check the passphrase works: `ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519_dell` asks for it and prints the public key. Forgotten? The key isn't used anywhere yet, so make it again and answer `y` to `Overwrite`.
- Passphrase: pick one I'll remember. With the agent (Step 4) it's typed rarely.
- If it asks `Overwrite (y/n)?`, the name is wrong: answer `n`.
- Prints the new key's fingerprint and a "randomart" picture (the same fingerprint drawn as a pattern).
- Done (Dec 3, 02:03): `id_ed25519_dell` and `id_ed25519_dell.pub` created, with a passphrase. `id_ed25519` (Jan 5) untouched.

Checking or changing the passphrase (see doubt #18 in [linux-doubts.md](linux-doubts.md)):

| Command | What it does |
|---|---|
| `ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519_dell` | Print the public key, worked out from the private key (`-y`). It has to unlock the key first, so it asks for the passphrase: a safe "do I still remember it?" test. |
| `ssh-keygen -p -f $env:USERPROFILE\.ssh\id_ed25519_dell` | Change the passphrase (`-p`): the old one, then the new one twice. `Enter` at both new prompts = no passphrase. The key itself stays the same, so the `.pub` still matches. |

- A forgotten passphrase can't be recovered or reset. Make a new key instead: re-run the Step 1 command and answer `y` to `Overwrite (y/n)?`, but only when it names `id_ed25519_dell` and that key isn't on any server yet.

#### Step 2: Put the public key on the Dell

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519_dell.pub atrocity@192.168.1.11:acer-to-dell.pub
```

- `scp <source> <user>@<host>:<destination>`: secure copy over SSH. A destination without `/` is relative to my home on the Dell. Asks for the Dell password, one of the last times.
- Copy files the other way: `scp atrocity@192.168.1.11:<file> .` (`.` = the current folder on the Acer).

Then on the Dell (in the SSH session):

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat ~/acer-to-dell.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/acer-to-dell.pub
ls -la ~/.ssh
cat ~/.ssh/authorized_keys      # one line: ssh-ed25519 AAAA... acer-to-dell
```

- `>>` appends, so several keys (one per device) can live in the file.
- `700` / `600`: sshd's StrictModes check refuses key files that other users could write to. With my umask `0002`, a new file would be `664`. 700 on the folder and 600 on the file is the safe standard on every server.
- One-command alternative from PowerShell (Linux has `ssh-copy-id` for this, Windows doesn't):

```powershell
type $env:USERPROFILE\.ssh\id_ed25519_dell.pub | ssh atrocity@192.168.1.11 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

#### Step 3: Log in with the key (Acer)

```powershell
ssh -i $env:USERPROFILE\.ssh\id_ed25519_dell atrocity@192.168.1.11
```

- `-i`: which private key to use.
- It asks `Enter passphrase for key '...id_ed25519_dell':`. That's the key's passphrase, checked on the Acer, not the Dell password.

Proof on the Dell:

```bash
journalctl -u ssh -n 5 --no-pager    # Accepted publickey for atrocity from 192.168.1.4 port <n> ssh2: ED25519 SHA256:<fp>
```

Compare `<fp>` with `ssh-keygen -lf $env:USERPROFILE\.ssh\id_ed25519_dell.pub` on the Acer: same key.

Without `-i`, ssh only tries the default names (`id_ed25519`, `id_rsa`...). The old key isn't in `authorized_keys`, so it falls back to the password. Step 5 fixes that.

#### Step 4: ssh-agent, type the passphrase once (Acer)

In PowerShell as Administrator (right-click PowerShell → Run as administrator), one time:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent                  # Status: Running
```

Then in a normal PowerShell:

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519_dell     # passphrase once
ssh-add -l                                         # the key's fingerprint = loaded
```

- Windows' agent keeps added keys across reboots, protected by my Windows login. Trade-off: anyone using my unlocked Windows account can use the key. Lock the screen when away (`Win + L`).
- Remove it from the agent: `ssh-add -d $env:USERPROFILE\.ssh\id_ed25519_dell`.
- The agent works with Windows' own `ssh` (PowerShell), not Git Bash's.

#### Step 5: A short name: `~/.ssh/config` (Acer)

```powershell
New-Item -ItemType File -Path $env:USERPROFILE\.ssh\config
notepad $env:USERPROFILE\.ssh\config
```

```text
Host dell
    HostName 192.168.1.11
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
```

| Line | Meaning |
|---|---|
| `Host dell` | The nickname I type |
| `HostName` | The real address. When the IP changes, edit this one line. |
| `User` | Login name, so no `atrocity@` |
| `IdentityFile` | Which key |
| `IdentitiesOnly yes` | Offer only this key, not every key in the agent. Avoids `Too many authentication failures` once there are several keys. |

- `New-Item` first: Notepad adds `.txt` to a new file name without an extension. The file must be called exactly `config`.
- Don't create it with `echo ... > config` in PowerShell 5.1: that writes UTF-16 text, which ssh can't read.

Then:

```powershell
ssh dell
ssh dell "uptime"
scp .\somefile.txt dell:~/
```

#### Step 6: Switch password logins off (Dell)

Only after `ssh dell` works with the key. Keep one SSH session open the whole time, so a mistake can be undone from it. The Dell's own keyboard and screen are the final fallback.

```bash
ls /etc/ssh/sshd_config.d/
sudo sshd -T | grep -Ei "^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication)"
```

- `sshd -T`: print the effective config, after reading every file. `-t` (lowercase) only checks the syntax.
- sshd uses the first value it reads for each setting. `/etc/ssh/sshd_config` starts with `Include /etc/ssh/sshd_config.d/*.conf`, read in alphabetical order. So a file named `00-...` wins over, for example, a `50-cloud-init.conf` that says `PasswordAuthentication yes`.

```bash
sudo nano /etc/ssh/sshd_config.d/00-keys-only.conf
```

```text
# Phase 2, Lesson 2: keys only
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t                     # no output = valid
sudo sshd -T | grep -Ei "^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin)"
sudo systemctl reload ssh        # re-read the config. Open sessions stay connected.
```

- `KbdInteractiveAuthentication`: the other way of typing a password (prompt-based). Off too, or passwords would still get in that way.
- `PermitRootLogin no`: nobody logs in as root directly. Admins log in as themselves and use sudo.

Test from the Acer, in a new window:

```powershell
ssh dell                                                                                  # works, with the key
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password atrocity@192.168.1.11 # Permission denied (publickey).
```

`Permission denied (publickey)` = the server now offers only one way in: a key.

Undo: `sudo rm /etc/ssh/sshd_config.d/00-keys-only.conf`, then `sudo systemctl reload ssh`.

If the Acer's key is ever lost: log in at the Dell's console, add the new device's public key to `~/.ssh/authorized_keys`. Remove a lost device's access: delete its line from that file.

#### Lesson 2 in Git Bash (my choice, Dec 8)

Git Bash uses the same commands as the Dell and shares the `C:\Users\ACER\.ssh` folder with Windows' ssh. See doubt #19 for the differences.

Step 2, check the key arrived (Dell):

```bash
ls -la ~/.ssh                   # always prints at least . and .., plus authorized_keys
cat ~/.ssh/authorized_keys      # ssh-ed25519 AAAA... acer-to-dell
```

- `mkdir -p`, `chmod`, `cat >>` and `rm` print nothing when they work. Linux's rule of silence: no news is good news. Errors always print.
- Key missing? Copy it with `ssh-copy-id` from Git Bash (Acer). It logs in with the password, creates `~/.ssh` with the right permissions, and appends the key. Run twice, it skips keys that are already there.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_dell.pub atrocity@192.168.1.8
```

My result (Dec 8): `cat ~/.ssh/authorized_keys` → one line, `ssh-ed25519 AAAAC3Nza...6/GI0 acer-to-dell`. Its fingerprint (`SHA256:I9zc...P0sg`) matches `id_ed25519_dell.pub` on the Acer, so the right key is installed.

- Compare two keys without reading the long line by eye: `echo "<key line>" | ssh-keygen -lf -`. The `-` means "read from stdin instead of a file".
- The line has three parts: key type (`ssh-ed25519`), the key itself (base64 text), and the comment from `-C`.
- A public key is safe to show. Only the private key (`id_ed25519_dell`, no `.pub`) must never be pasted anywhere.

Step 3, test the key (Git Bash):

```bash
ssh -i ~/.ssh/id_ed25519_dell atrocity@192.168.1.8
```

- Asks `Enter passphrase for key`, I type it, I'm in: the key works. Then on the Dell: `journalctl -u ssh -n 5 --no-pager` → `Accepted publickey`.
- Asks the passphrase and then `password:` anyway: the passphrase was wrong or empty, so ssh skipped the key (see below).
- Asks only `password:`: the key isn't in `authorized_keys`. Run `ssh-copy-id` above.

My first try (Dec 7, 19:51): passphrase prompt, then password prompt. Journal: `Accepted password for atrocity from 192.168.1.4`. The key wasn't used.

Which side failed? Ask the Dell if it accepts the key, without logging in (Git Bash, Acer):

```bash
ssh -v -o BatchMode=yes -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i ~/.ssh/id_ed25519_dell.pub atrocity@192.168.1.8 exit 2>&1 | grep -iE "offering|accepts key|denied"
```

```text
debug1: Offering public key: /c/Users/ACER/.ssh/id_ed25519_dell.pub ED25519 SHA256:I9zc...P0sg explicit
debug1: Server accepts key: /c/Users/ACER/.ssh/id_ed25519_dell.pub ED25519 SHA256:I9zc...P0sg explicit
atrocity@192.168.1.8: Permission denied (publickey,password).
```

- `-v` (verbose): print every step of the connection. `-vv`, `-vvv` = more detail. The first tool for any SSH problem.
- `-i <file>.pub`: offer only the public half. The server says whether it would accept it before any secret is needed.
- `BatchMode=yes`: never ask for anything, fail instead. `Permission denied` at the end is expected: no private key was used.
- `Server accepts key` = the Dell side is right (`authorized_keys`, permissions). So the problem was on the Acer: the passphrase.
- Empty passphrase (just `Enter`) = ssh skips that key silently and moves on to the password. A wrong one = `Bad passphrase, try again`.

Check the passphrase on its own (Git Bash):

```bash
ssh-keygen -y -f ~/.ssh/id_ed25519_dell
```

- Prints `ssh-ed25519 AAAA... acer-to-dell` = correct passphrase. Then run the Step 3 command again and type it.
- `incorrect passphrase supplied to decrypt private key` = wrong. Forgotten? Make a new key and replace the old one:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_dell -C "acer-to-dell"     # Overwrite? y. New passphrase I'll remember.
ssh-copy-id -i ~/.ssh/id_ed25519_dell.pub atrocity@192.168.1.8        # password login still works, so this is fine
```

Then on the Dell, remove the old key's line:

```bash
ssh-keygen -lf ~/.ssh/authorized_keys       # one fingerprint per line
nano ~/.ssh/authorized_keys                 # delete the line that isn't the new key (Ctrl + K), save
```

Step 5 before Step 4, the config file (Git Bash on the Acer, not on the Dell):

```bash
nano ~/.ssh/config
```

```text
Host dell
    HostName 192.168.1.8
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
    AddKeysToAgent yes
```

- `AddKeysToAgent yes`: after the first passphrase, the key goes into the running agent, so later logins in that window don't ask.
- The same file works for Windows' ssh too.
- `~/.ssh/config` configures the client, so it lives on the machine I connect from. I first made it on the Dell by mistake (in the SSH session): there it would configure ssh going out from the Dell, and the key it names doesn't exist there. Removed with `rm ~/.ssh/config` on the Dell.
- Which machine am I on? The prompt says. Git Bash on the Acer: `ACER@<pc-name> MINGW64 ~`. The Dell: `atrocity@atrocity-old-dell:~$`.

Nested sessions: I then ran `ssh ... atrocity@192.168.1.8` inside the Dell session, so the Dell logged in to itself (Acer → Dell → Dell). The prompt looks the same in both, so it's easy to miss.

- Clues: `Warning: Identity file /home/atrocity/.ssh/id_ed25519_dell not accessible` (a Linux path: ssh was running on the Dell), and the journal line `Accepted password for atrocity from 192.168.1.8`, which is the Dell's own IP.
- Check: `echo $SSH_CONNECTION`. Inner session = `192.168.1.8 <port> 192.168.1.8 22`. Outer session = `192.168.1.4 <port> 192.168.1.8 22`.
- Get out: `exit` once per level.
- Useful side effect: the Dell showed its own host key fingerprint, `SHA256:uKb8/UQSTd2MrIOTEaXcDDhXXkNH7Lnf4pD57z/rXWE`. Same as the Acer saw on first connect, and the same `ssh -v` shows (`Server host key`). The Lesson 1 fingerprint check is done.
- It also created `~/.ssh/known_hosts` on the Dell, with the Dell itself in it. Harmless.

Step 4, an agent in Git Bash: add to `~/.bashrc` on the Acer (`nano ~/.bashrc`):

```bash
# One ssh-agent per Git Bash window, stopped when the window closes
if [ -z "$SSH_AUTH_SOCK" ]; then
  eval "$(ssh-agent -s)" > /dev/null
  trap 'ssh-agent -k > /dev/null' EXIT
fi
```

- `ssh-agent -s` prints two variables (`SSH_AUTH_SOCK`, `SSH_AGENT_PID`). `eval` runs that output, so this shell knows where the agent is.
- `[ -z "$SSH_AUTH_SOCK" ]`: only if no agent is known yet. `trap ... EXIT`: kill the agent when the window closes, so they don't pile up.
- Open a new Git Bash window to load it. First `ssh dell` asks the passphrase, the rest in that window don't. `ssh-add -l` lists loaded keys.
- First time Git Bash sees a `~/.bashrc` without a `~/.bash_profile`, it prints a warning and creates `~/.bash_profile` that loads `~/.bashrc`. That's fine.
- Skipping the agent is fine too: then every login asks for the passphrase.

Then: `ssh dell`, `ssh dell "uptime"`, `scp file.txt dell:~/`.

### Lesson 5: Firewall (UFW)

Goal: block every incoming connection by default, allow only SSH from the home Wi-Fi, and prove it works. Lesson 4 showed why: any program listening on `0.0.0.0` was reachable from the whole Wi-Fi, and the Dell has a public IPv6 address.

#### Definitions

| Term | Definition |
|---|---|
| Firewall | Rules that decide which network packets may enter or leave a machine |
| netfilter | The packet-filtering part of the Linux kernel. It does the actual work. |
| nftables / iptables | Tools that load rules into netfilter. On Ubuntu, `iptables` is a compatibility layer on top of nftables. |
| UFW | Uncomplicated Firewall: Ubuntu's simple front end. I type `ufw allow 22/tcp`, it writes the netfilter rules. |
| Inbound / outbound | Traffic arriving at / leaving the Dell |
| Default policy | What happens to a packet that no rule matches |
| Stateful | The firewall tracks connections (conntrack). Replies to connections the Dell started itself are let in automatically, so DNS, `apt update` and `curl` keep working under "deny incoming". |
| allow | Let it in |
| deny | Drop it silently. The sender hears nothing and gives up: `Connection timed out`. |
| reject | Refuse it. The sender gets an error at once: `Connection refused`. |
| limit | Allow, but block an address that opens 6 or more connections within 30 seconds. Slows down password-guessing bots. |
| First match wins | Rules are checked top to bottom, and the first one that matches decides. `ufw status numbered` shows the order. |

The plan:

```text
Default incoming:  deny     everything that arrives is dropped...
Default outgoing:  allow    ...except replies to the Dell's own connections
Exception:         TCP 22 from 192.168.1.0/24 only (home Wi-Fi)
```

- LAN-only SSH: `ssh dell` from the Acer keeps working, but nothing outside `192.168.1.x` can reach port 22. The rule is IPv4-only, so SSH over the public IPv6 address is blocked completely.
- Tailscale (Lesson 7) will get its own rule for its own interface.

Allowed without any rule (UFW's built-in rules in `/etc/ufw/before.rules` and `before6.rules`):

| Built-in | Why |
|---|---|
| Loopback (`lo`) | Everything inside the Dell: `127.0.0.53` DNS, `localhost` connections |
| Replies to the Dell's own connections | Stateful filtering |
| DHCP replies (UDP 67 → 68, and DHCPv6) | Keeps the IP lease from the router |
| Ping (ICMP echo request) | So `ping 192.168.1.8` still answers |
| Essential ICMPv6 | IPv6 can't work without it (neighbour discovery, router adverts) |
| mDNS (UDP 5353 multicast) | Local name discovery |

#### Command reference

| Command | What it does |
|---|---|
| `sudo ufw status verbose` | On or off, default policies, logging, every rule |
| `sudo ufw status numbered` | Rules with their numbers, in the order they're checked |
| `sudo ufw show added` | Rules added so far, as commands. Works before `enable`. |
| `sudo ufw show listening` | Every listening port and the rule that applies to it |
| `sudo ufw default deny incoming` | Default policy for inbound traffic |
| `sudo ufw allow 22/tcp` | Port 22 from anywhere, IPv4 and IPv6 |
| `sudo ufw allow from <net> to any port <p> proto tcp` | A port from one network only |
| `... comment 'text'` | A note shown in `status`. Explains later why a rule exists. |
| `sudo ufw deny` / `reject` / `limit <rule>` | The other actions |
| `sudo ufw insert 1 <rule>` | Put a rule at the top |
| `sudo ufw delete <number>` | Remove a rule by its number |
| `sudo ufw delete <rule>` | Remove a rule by repeating it |
| `sudo ufw enable` / `disable` | Switch on (and at every boot) / off |
| `sudo ufw reload` | Re-read the rule files |
| `sudo ufw reset` | Delete all rules and switch off. Keeps a backup of the old rule files. |
| `sudo ufw logging low` / `medium` / `off` | How much gets logged. `low` = blocked packets. |
| `sudo ufw app list` / `app info <name>` | Ready-made profiles from `/etc/ufw/applications.d/` |
| `sudo iptables -S` | Every IPv4 rule UFW wrote into the kernel, printed as commands. `\| wc -l` counts them. `ip6tables -S` for IPv6. See doubt #25. |
| `sudo iptables -S \| grep -- '--dport 22'` | Find one rule. `--` = "options end here", so grep searches for `--dport 22` instead of treating it as an option. |
| `sudo iptables -L <chain> -v -n` | One chain's rules as a table, with counters. `-L` = list, `-v` = add the `pkts` / `bytes` each rule has matched (back to 0 at reboot and when UFW reloads), `-n` = numbers instead of names. Example: `sudo iptables -L ufw-not-local -v -n`. |

#### Part 1: Look first (read-only)

```bash
dpkg -l ufw                       # ii = installed (part of ubuntu-server). Missing: sudo apt install ufw
sudo ufw status verbose           # Status: inactive
grep IPV6 /etc/default/ufw        # IPV6=yes: every rule covers IPv4 and IPv6
sudo ufw app list                 # OpenSSH
sudo ufw app info OpenSSH         # Ports: 22/tcp
```

#### Part 2: Rules first, then switch on

Lockout risk: if UFW starts without the SSH rule, `ssh dell` stops working. Rule first, enable second. Keep the current SSH session open. Fallback if it goes wrong: open the lid, log in at the Dell's console, `sudo ufw disable`.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH from home LAN'
sudo ufw show added               # read it: the SSH rule must be there
```

Optional safety net, like `netplan try`:

```bash
sudo systemd-run --unit=ufw-undo --on-active=5min /usr/sbin/ufw disable
systemctl list-timers ufw-undo.timer     # shows when it fires
```

- `systemd-run --on-active=5min` = a one-off timer: in 5 minutes, systemd runs `ufw disable`. Locked out = wait 5 minutes and SSH works again.
- Once everything works, cancel it: `sudo systemctl stop ufw-undo.timer`.

Switch on:

```bash
sudo ufw enable                   # "Command may disrupt existing ssh connections. Proceed with operation (y|n)?"  y
sudo ufw status verbose
systemctl is-enabled ufw          # enabled = comes back at every boot
```

Expected:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.1.0/24             # SSH from home LAN
```

- The open SSH session survives: it's an existing connection, and the stateful rules let it carry on.
- `deny (routed)` = the Dell doesn't pass traffic through for other machines. Matters later for Docker (Phase 4) and Tailscale (Lesson 7).
- `New profiles: skip` = installing a package with a UFW profile doesn't open anything by itself.
- Boot: `ENABLED=yes` is written to `/etc/ufw/ufw.conf`, and `ufw.service` loads the rules at boot.

#### Part 3: Test it

1. Acer, a new Git Bash window: `ssh dell`. Works = the SSH rule is right. Then cancel the safety net (`sudo systemctl stop ufw-undo.timer`).

2. A blocked port, knocked from the street:

```bash
nc -l 5000                                                   # Dell, window A
curl -v --connect-timeout 5 telnet://192.168.1.8:5000        # Acer, window B
```

- Before the firewall: `Established connection`. Now: `Connection timed out after 500x milliseconds`. `deny` dropped the knock without a word, so curl waited and gave up.
- `--connect-timeout 5` = give up after 5 s instead of the default ~2 minutes.

3. The inside door still works. Dell, a second `ssh dell` window, while `nc -l 5000` runs:

```bash
nc localhost 5000                 # type a line: it arrives. Loopback is never filtered.
```

4. The firewall's log:

```bash
journalctl -k --since "5 min ago" | grep "UFW BLOCK" | tail -n 3
```

```text
[UFW BLOCK] IN=wlp3s0 OUT= MAC=<macs> SRC=192.168.1.12 DST=192.168.1.8 LEN=52 ... TTL=128 ... PROTO=TCP SPT=<port> DPT=5000 WINDOW=64240 RES=0x00 SYN URGP=0
```

| Field | Meaning |
|---|---|
| `IN=wlp3s0` | Arrived on the Wi-Fi interface |
| `MAC=` | Both MAC addresses (keep out of the notes) |
| `SRC` / `DST` | From the Acer, to the Dell |
| `TTL=128` | Windows starts its packets at 128, Linux at 64: the sender is a Windows machine |
| `PROTO=TCP SPT=... DPT=5000` | TCP, from the Acer's random port to port 5000 |
| `SYN` | The first packet of the TCP handshake: someone trying to open a connection |

- `-k` = kernel messages. The log is written by netfilter inside the kernel. `/var/log/ufw.log` has the same lines.
- Expect some noise too: blocked broadcasts and multicast from other devices on the Wi-Fi (`DST=192.168.1.255`, `224.0.0.x`, `ff02::...`). Normal.
- Hide the router's IGMP noise to see the rest: `journalctl -k -b | grep 'UFW BLOCK' | grep -v 'PROTO=2'`. `-b` = this boot only, `grep -v` = drop the lines that match.

#### Part 4: Opening and closing a port

Open 5000 to the home Wi-Fi for a test, then remove it again. The same steps will open a test port for the Node.js API in Phase 3.

```bash
sudo ufw allow from 192.168.1.0/24 to any port 5000 proto tcp comment 'nc test'
sudo ufw status numbered
```

Repeat the knock from Part 3: `Established connection` again. Then remove the rule:

```bash
sudo ufw status numbered          # [ 2] 5000/tcp   ALLOW IN   192.168.1.0/24   # nc test
sudo ufw delete 2                 # shows the rule, asks to confirm: y
sudo ufw status numbered          # only the SSH rule left
```

- Numbers shift after each delete. Always list again before deleting the next one.
- Never delete rule 1 (SSH) by mistake. Read the line it shows before answering `y`.

Optional, deny vs reject:

```bash
sudo ufw reject from 192.168.1.0/24 to any port 5001 proto tcp comment 'reject test'
```

Acer: `curl -v --connect-timeout 5 telnet://192.168.1.8:5001` → `Connection refused`, without waiting. Remove it with `sudo ufw delete` afterwards.

| | `deny` (drop) | `reject` |
|---|---|---|
| Sender sees | Nothing, then `timed out` | `Connection refused` at once |
| Good for | Strangers: they learn nothing, and slow scans waste their time | Trusted networks: programs fail fast instead of hanging |

#### Two layers, and what comes later

Two separate protections, both worth having (defence in depth):
1. The listen address: a program on `127.0.0.1` is an inside door, unreachable from the network even with no firewall.
2. The firewall: even a program that listens on `0.0.0.0` by mistake stays unreachable unless a rule allows it.

Coming later:
- Phase 3: Node.js on 3000, databases on 5432 / 27017 / 6379. Databases on `127.0.0.1` only. The API gets a temporary LAN rule for testing, then sits behind Nginx.
- Phase 4, Docker: ports published with `-p 8080:80` bypass UFW, because Docker inserts its own netfilter rules ahead of UFW's. Fix: publish to `127.0.0.1:8080:80`, or put rules in Docker's `DOCKER-USER` chain.
- Lesson 7, Tailscale: `sudo ufw allow in on tailscale0`.
- Phase 5: `sudo ufw allow 80,443/tcp` for Nginx, only when a site really needs to be reachable.

Undo everything: `sudo ufw disable` (rules kept) or `sudo ufw reset` (rules deleted).

#### My Lesson 5 results (Dec 18)

```text
dpkg -l ufw              ii  ufw  0.36.2-9build1
sudo ufw status verbose  Status: inactive
grep IPV6 /etc/default/ufw   IPV6=yes
sudo ufw enable          Firewall is active and enabled on system startup
sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
22/tcp                     ALLOW IN    192.168.1.0/24             # SSH from home LAN
```

- `disabled (routed)` (not `deny`): the kernel's IP forwarding is off, so there's nothing to route. It changes once Docker or Tailscale switch forwarding on.
- Tested from the Acer by Kiro (read-only probes, no login), firewall on, SSH rule in place: port 5000 → `Connection timed out after 5010 milliseconds` (before the firewall: `refused` or `Established`). Port 22 → sshd answered, offering `publickey`. Firewall works.
- My own `curl telnet://192.168.1.8:5000` ran on the Dell, so it connected (`Established`) even with no rule for 5000. A machine talking to its own address goes through the loopback interface internally, and UFW never filters loopback. To test the firewall, the knock must come from another machine.
- `systemd-run` the second time: `Unit ufw-undo.timer was already loaded`. Only one unit per name at a time. When the first timer fired (after 5 minutes, it ran `ufw disable`), the name was free again. That's also why `ufw enable` had to be run again.

The `UFW BLOCK` lines:

```text
[UFW BLOCK] IN=wlp3s0 OUT= MAC=<macs> SRC=192.168.1.1 DST=224.0.0.1 LEN=32 TOS=0x00 PREC=0x00 TTL=1 ID=... DF PROTO=2
```

- From the router, every 15 s, to `224.0.0.1` ("all hosts on this network", a multicast address). `PROTO=2` = IGMP: the router asking "which multicast groups are you in?". `TTL=1` = never leaves the LAN. Harmless noise, blocked because no rule allows it.
- `MAC=` holds 14 bytes: destination MAC (6), source MAC (6), and `08:00` = "an IPv4 packet follows".
- UFW's logging is rate-limited: about 3 lines a minute after a first burst of 10 (`limit: avg 3/min burst 10` in `sudo iptables -L ufw-not-local -v -n`). The log is a sample. The rule counters count every packet.
- Dec 23: a second kind of line, `SRC=192.168.1.13 DST=192.168.1.1 ... PROTO=UDP`: another device's packets for the router, handed to the Dell. See the troubleshooting log.

Mistake: I deleted the SSH rule.

```text
[ 1] 22/tcp     ALLOW IN  192.168.1.0/24   # SSH from home LAN
[ 2] 5000/tcp   ALLOW IN  192.168.1.0/24   # nc test
sudo ufw delete 1
Deleting:
 allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH from home LAN'
Proceed with operation (y|n)? y
```

Then I also stopped the safety-net timer. Result, checked from the Acer: `ssh: connect to host 192.168.1.8 port 22: Connection timed out`. Open sessions kept working (established connections), new ones were dropped. See the troubleshooting log.

### Lesson 6: Port forwarding and reverse proxies

Goal: understand the three ways traffic gets passed along to a program that isn't directly reachable: router port forwarding (and why CGNAT rules it out), SSH tunnels (hands-on, safe), and reverse proxies (the Nginx setup for Phase 3 and 5).

#### Definitions

| Term | Definition |
|---|---|
| Port forwarding (router) | A router rule: "traffic arriving on my public address, port X, goes to this LAN device, port Y". Technically DNAT (Destination NAT): the router rewrites the destination address. |
| UPnP / NAT-PMP | Protocols that let programs on the LAN open port forwards on the router by themselves (game consoles, torrent apps). Convenient, but any program can use it, including malware. |
| Tunnel | A connection carried inside another connection. With SSH, other traffic rides inside the encrypted SSH connection. |
| SSH local forward (`-L`) | "Open a port on my machine (the Acer). Whatever connects to it, carry it through SSH and deliver it to an address seen from the server (the Dell)." |
| SSH remote forward (`-R`) | The reverse: "open a port on the server, deliver connections back to my side". How a machine behind CGNAT can be reached through a public server (doubt #24). |
| SSH dynamic forward (`-D`) | A SOCKS proxy on my machine: programs that use it browse as if they were on the server. |
| Proxy (forward proxy) | Sits in front of clients and talks to servers on their behalf. Office web proxies, VPN-like browsing. |
| Reverse proxy | Sits in front of servers and takes requests on their behalf. Clients only ever talk to the proxy. Nginx, Caddy, Traefik, Cloudflare. |
| Upstream / backend | The program behind the reverse proxy, e.g. Node.js on `127.0.0.1:3000` |
| Virtual host | One web server, many sites. It picks the site from the `Host` header (HTTP) or the SNI name (HTTPS) the client sends. |
| TLS termination | The reverse proxy handles HTTPS (certificates, encryption). The app behind it speaks plain HTTP on localhost. |
| `X-Forwarded-For` | A header the proxy adds with the real client's IP, because the app only ever sees the proxy's address |

Forward proxy vs reverse proxy:

| | Forward proxy | Reverse proxy |
|---|---|---|
| Works for | The clients | The servers |
| Who configures it | The client (browser proxy settings) | The site owner. Clients don't know it's there. |
| Hides | Who the client is | What runs behind it (ports, apps, machines) |
| Example | Office proxy, SSH `-D` | Nginx in front of my Node.js API |

#### Part 1: Router port forwarding, and why it's out

```text
What port forwarding would do:

Internet  ──>  router's public IPv4 : 2222   ──DNAT──>   Dell 192.168.1.8 : 22
              (the router rewrites the destination, the Dell answers through the router)

What my home actually has (CGNAT):

Internet  ──>  Airtel's shared public IPv4  ──>  Airtel CGNAT (not mine)  ──>  my router 100.6.x.x  ──>  Dell
                                                    ^ no forward here = the knock never reaches my router
```

- A router forward only works if the internet can reach the router. Under CGNAT it can't: the first NAT is Airtel's, and I have no control over it. So router port forwarding is ruled out for IPv4, whatever I set on the router.
- That's fine. An open port to the internet is a target for every scanner. The ways in that work for me all connect outward from the Dell (doubt #24).
- IPv6 has no NAT. There, the equivalent is a "pinhole" in the router's IPv6 firewall. Not needed: UFW on the Dell blocks inbound IPv6 anyway (Lesson 5).

Read-only look at the router (`http://192.168.1.1`), changing nothing:
- Find the "Port Forwarding" / "Virtual Server" / "NAT" page. It should be empty.
- Find UPnP. On = any program on my Wi-Fi may open forwards. Under CGNAT those forwards lead nowhere for IPv4, so it's mostly harmless here, but switching it off is the safer default if nothing at home needs it (some games and consoles do).
- Note in the notes only "empty / on / off", no addresses.

#### Part 2: SSH tunnels (hands-on)

The idea: reach a program on the Dell that listens on `127.0.0.1` only (an inside door), from the Acer, without opening any port in the firewall. The traffic enters through port 22, inside SSH, and sshd delivers it on the Dell's loopback.

```text
Acer browser ──> localhost:8080 ──(inside the SSH connection, port 22)──> sshd on the Dell ──> 127.0.0.1:8080 (python web server)
```

1. A tiny website on the Dell, inside door only:

```bash
python3 --version                                   # installed with Ubuntu Server
mkdir -p ~/www
echo "<h1>Hello from the Dell</h1>" > ~/www/index.html
cd ~/www
python3 -m http.server 8080 --bind 127.0.0.1        # leave it running. Ctrl + C stops it.
```

- `python3 -m http.server`: Python's built-in test web server. It serves the files of the folder it starts in, so it starts in `~/www`, which holds nothing private.
- `--bind 127.0.0.1` = listen on the inside door only. Without it, it would bind to every address.
- A development tool only: never as a real server.

2. Check the door, Dell, a second `ssh dell` window:

```bash
sudo ss -tlnp | grep 8080          # LISTEN 127.0.0.1:8080 ... python3
curl -s http://127.0.0.1:8080      # <h1>Hello from the Dell</h1>
```

3. From the Acer without a tunnel: blocked twice.

```bash
curl -v --connect-timeout 5 http://192.168.1.8:8080      # Connection timed out
```

- Layer 1: UFW drops it (timed out). Layer 2: even with no firewall, nothing listens on `192.168.1.8:8080`, so it would be refused.

4. The tunnel, Acer, a new Git Bash window:

```bash
ssh -N -L 8080:127.0.0.1:8080 dell                 # no output, no prompt: the tunnel is open. Ctrl + C closes it.
```

- `-L 8080:127.0.0.1:8080` = `-L <Acer port>:<address as seen from the Dell>:<Dell port>`. `127.0.0.1` here means the Dell's own loopback, because the Dell resolves it.
- `-N` = don't open a shell, just carry the tunnel.
- Port 8080 was free on the Acer (checked Dec 18). If it says `bind: Address already in use`, pick another Acer port: `-L 18080:127.0.0.1:8080`, then use `localhost:18080`.

5. Use it, Acer, another Git Bash window, or a browser:

```bash
curl -i http://localhost:8080      # HTTP/1.0 200 OK ... Server: SimpleHTTP/0.6 Python/3.x ... <h1>Hello from the Dell</h1>
```

Browser on the Acer: `http://localhost:8080`. The Dell's page, through a port the firewall never opened.

6. Who does the Dell think asked? The python window shows one line per request:

```text
127.0.0.1 - - [18/Dec/2026 20:10:05] "GET / HTTP/1.1" 200 -
```

- The client address is `127.0.0.1`, not the Acer's `192.168.1.12`. From the web server's point of view, the request came from sshd on the same machine.
- A reverse proxy has the same effect (Part 3): the app only sees the proxy. Hence `X-Forwarded-For`, and Express's `app.set('trust proxy', 1)` so `req.ip` shows the real client.

7. Clean up: `Ctrl + C` in the tunnel window and in the python window.

Optional: see a raw HTTP request (the `Host` header that virtual hosts depend on).

```bash
nc -l 127.0.0.1 8081                               # Dell
ssh -N -L 8081:127.0.0.1:8081 dell                 # Acer, window 2
curl -s http://localhost:8081/hello -H "X-Test: 1" # Acer, window 3 (it waits: nc never answers. Ctrl + C)
```

nc on the Dell prints exactly what curl sent:

```text
GET /hello HTTP/1.1
Host: localhost:8081
User-Agent: curl/8.x
Accept: */*
X-Test: 1
```

- `Host:` = the name the client typed. A reverse proxy reads it to pick the site: `api.example.com` → the API, `example.com` → the frontend, all on one IP and one port.
- One `ssh` can carry several tunnels: `ssh -N -L 8080:127.0.0.1:8080 -L 8081:127.0.0.1:8081 dell`.

A permanent shortcut for a tunnel, in the Acer's `~/.ssh/config`:

```text
Host dell-web
    HostName 192.168.1.8
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
    LocalForward 8080 127.0.0.1:8080
```

Then `ssh -N dell-web` opens the tunnel.

Uses later:
- Phase 3: open the PostgreSQL or MongoDB GUI on the Acer against the database on the Dell, while the database listens on `127.0.0.1` only: `ssh -N -L 5432:127.0.0.1:5432 dell`.
- Admin dashboards (Grafana, Docker UIs) without opening their ports.
- The catch: anyone who can SSH in can reach every inside door. One more reason keys-only SSH matters. sshd can switch tunnels off per user (`AllowTcpForwarding no`), for example for the `deploy` account later.

#### Part 3: Reverse proxies (concept, built in Phase 3)

```text
                  Wi-Fi or internet
                         |
                 [ Nginx :80 / :443 ]        the one public door (UFW allows 80, 443)
                  /        |        \
   Host: example.com   Host: api.example.com   /static/...
        |                  |                      |
 React build files   Node.js 127.0.0.1:3000   files on disk
                           |
                  MongoDB 127.0.0.1:27017     inside door only
```

What a reverse proxy does for my apps:

| Job | What it means |
|---|---|
| One public door | Only 80 and 443 open in the firewall. Apps stay on `127.0.0.1`. |
| Routing | By name (`Host` header / SNI) or by path (`/api/` → Node, `/` → React) |
| TLS termination | HTTPS certificates live in one place (Let's Encrypt, Phase 5). Apps speak plain HTTP on localhost. |
| Static files | Serves the React build directly, faster than Node |
| Hides the backend | Visitors never see port 3000 or which framework runs it |
| Load balancing | Several copies of the API behind one name |
| Protection | Rate limits, request size limits, timeouts, before anything reaches my code |

A preview of the Nginx config I'll write in Phase 3 (read only, nothing to install yet):

```nginx
server {
    listen 80;
    server_name api.dell.home;                     # the virtual host: matched against the Host header

    location / {
        proxy_pass http://127.0.0.1:3000;          # the upstream: my Node.js API on the inside door
        proxy_set_header Host $host;               # pass on the name the client asked for
        proxy_set_header X-Real-IP $remote_addr;   # the client's real IP
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme; # http or https, so the app builds correct links
    }
}
```

Reverse proxies in the wild (Dell or Acer):

```bash
curl -sI https://github.com | grep -iE "^(server|via|x-served-by)"
curl -sI https://www.cloudflare.com | grep -iE "^(server|cf-ray)"
```

- `server:` names the proxy or web server in front, not the app behind it. `cf-ray` = the request went through Cloudflare's reverse proxy.
- Cloudflare Tunnel (the CGNAT-friendly way to publish a site, Phase 5) is a reverse proxy at Cloudflare's edge, reached by a connection the Dell opens outward. Port forwarding turned inside out.

#### My Lesson 6 results (Dec 19)

Part 1: no UPnP setting found on the router's pages. Common on ISP-supplied routers: it's either missing, always on, or under a page like Advanced / NAT / Application. Under CGNAT it can't open anything to the internet over IPv4 anyway. A discovery probe from the Acer (SSDP, the protocol UPnP devices answer on, UDP 1900) hung in Kiro's shell, so it's still unknown whether the router speaks UPnP. Not worth chasing.

Part 2:

```text
D (Acer, no tunnel):  curl -v --connect-timeout 5 http://192.168.1.8:8080
                      * Connection timed out after 5011 milliseconds         <- UFW dropped it
A (Dell, python):     Serving HTTP on 127.0.0.1 port 8080 (http://127.0.0.1:8080/) ...
                      127.0.0.1 - - [19/Dec/2026 19:05:20] "GET / HTTP/1.1" 200 -
C (Acer, tunnel):     ssh -N -L 8080:127.0.0.1:8080 dell   -> typed "hello", then the prompt came back = tunnel closed
```

- The `hello` typed in windows A and C went nowhere. `python3 -m http.server` and `ssh -N` don't read the keyboard. The terminal only echoes what I type. (Unlike `nc`, which sends every line.)
- One request reached python, from `127.0.0.1`. It could have been window B's `curl` on the Dell or a request through the tunnel: the server can't tell them apart. That's the point of Part 2 (and of `X-Forwarded-For` behind a reverse proxy).
- Prove it was the tunnel: mark the request. With the tunnel open in C (don't type there), in D: `curl -i http://localhost:8080/index.html`. python logs `"GET /index.html HTTP/1.1" 200 -`, still from `127.0.0.1`. The earlier request was `GET /`, so the path tells them apart. (First plan was `?from=acer`, but quotes and `?` caused paste trouble, see the troubleshooting log.)

Through the tunnel (Dec 19, 19:22):

```text
D (Acer):  curl -i http://localhost:8080/index.html
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Sat, 19 Dec 2026 19:22:07 GMT
Content-type: text/html
Content-Length: 29
Last-Modified: Sat, 19 Dec 2026 19:04:25 GMT

<h1>Hello from the Dell</h1>
```

- Same port 8080: straight to `192.168.1.8:8080` = timed out (firewall), via `localhost:8080` + the tunnel = the page. No firewall rule was opened. The request travelled inside port 22.
- `HTTP/1.0`: python's test server speaks the old version (one request per connection). Nginx and Node speak HTTP/1.1 and HTTP/2.
- `Server: SimpleHTTP/0.6 Python/3.14.4` announces the exact software and version, which helps attackers look up known bugs. A reverse proxy hides that (`server_tokens off;` in Nginx).
- `Content-Length: 29` = the file's size: 28 characters + the newline `echo` added. `Last-Modified` = when `echo` wrote the file (19:04:25). `Date` is always GMT (UTC).

Part 3, reverse proxies in the wild:

```text
curl -sI https://github.com          ->  Server: github.com
curl -sI https://www.cloudflare.com  ->  Server: cloudflare
                                         CF-RAY: <request id>-DEL
```

- `Server: github.com`: GitHub's own edge answers and says nothing about what runs behind it (no `via`, no `x-served-by`). Hiding the backend, as a reverse proxy should.
- `CF-RAY`: Cloudflare's ID for this one request (support quotes it on error pages). The suffix is the airport code of the Cloudflare data centre that served it: `DEL` = Delhi, the nearest edge. The same reverse proxy runs in hundreds of cities, and each visitor reaches the closest.

### Lesson 7: Tailscale (reach the Dell from outside home)

Goal: `ssh` to the Dell from anywhere (office, phone hotspot) without opening any port to the internet. CGNAT rules out port forwarding (Lesson 4), so both machines connect outward to Tailscale, and Tailscale links them.

#### Definitions

| Term | Definition |
|---|---|
| VPN | Virtual Private Network: an encrypted network laid over another network (the internet) |
| Hub-and-spoke VPN | Classic setup: every device connects to one central VPN server, and all traffic passes through it |
| Mesh VPN | Every device connects directly to every other. No central server in the traffic path. Tailscale and ZeroTier work this way. |
| WireGuard | The modern, small, fast VPN protocol Tailscale is built on. Runs over UDP. Each device has a key pair, much like SSH keys. |
| Tailnet | My private Tailscale network: every device signed in with my account |
| Coordination server (control plane) | Tailscale's servers: they log devices in, hand out addresses and public keys, and tell each device how to find the others. They never see the traffic itself. |
| Data plane | The actual encrypted traffic, device to device |
| NAT traversal (hole punching) | Both devices send UDP packets toward each other at the same moment. Each NAT sees an outgoing packet and lets the other side's reply in. Works through most NATs, CGNAT often included. |
| DERP relay | Tailscale's relay servers. When a direct path can't be found, traffic bounces through the nearest one, still end-to-end encrypted. Works over HTTPS (TCP 443), so it gets through strict networks. |
| Tailscale IP | Each device gets a fixed address in `100.64.0.0/10` (the shared CGNAT range, reused because ordinary networks don't use it), plus an IPv6 one in `fd7a:115c:a1e0::/48` |
| `tailscale0` | The virtual network interface Tailscale creates on Linux |
| MagicDNS | Devices reachable by name inside the tailnet: `ssh atrocity@atrocity-old-dell` |
| Key expiry | Device logins expire after 180 days by default. The device then drops off the tailnet until someone logs it in again. |
| ACLs (access controls) | Tailnet-wide rules for which device may reach which. Default: all my devices can reach each other. |

How it fits my setup:

```text
  Acer at the office                                  Dell at home (behind Airtel CGNAT)
  tailscaled  ──outbound──>  Tailscale coordination  <──outbound──  tailscaled
       \                     (keys, addresses only)                    /
        \______________ WireGuard, UDP, end-to-end encrypted ________/
                  direct if hole punching works, otherwise via a DERP relay
  ssh atrocity@<dell-tailscale-ip>  ──>  tailscale0 on the Dell  ──>  sshd (still asks for my key)
```

- Nothing on the router changes, and UFW still blocks everything from the internet. The Dell only makes outgoing connections.
- Two layers of keys: WireGuard decides which devices may join the tailnet, my SSH key decides who may log in.
- Trust: the account logs in through Google, Microsoft or GitHub. Tailscale's servers know my device names, Tailscale IPs and public IPs, but can't read the traffic. Free on the Personal plan.
- Work devices: check company policy before installing VPN software on a work laptop, or connecting from the office network (doubt #17).

Tailscale SSH vs my own SSH: Tailscale can replace sshd's login with its own (`tailscale up --ssh`, logins approved by the Tailscale account). Not using it: my keys-only OpenSSH from Lesson 2 keeps working the same at home and away, and doesn't depend on Tailscale's login.

#### Part 1: Account and the Acer

1. Acer browser: `https://tailscale.com/download` → Windows → install. Or from the Acer: `winget install tailscale.tailscale` (in PowerShell).
2. The Tailscale icon in the taskbar tray → Log in → pick Google / Microsoft / GitHub. This account owns the tailnet.
3. Check in Git Bash:

```bash
tailscale status          # one line: the Acer, with its 100.x.y.z address
tailscale ip -4           # the Acer's Tailscale IPv4
```

If `tailscale: command not found`: `"/c/Program Files/Tailscale/tailscale.exe" status`, or open a new Git Bash window (the installer updates `PATH`, which only new windows see).

#### Part 2: The Dell

Read the install script before running it. `curl ... | sh` runs whatever the server sends, unseen. Downloading first means I can look.

```bash
curl -fsSL https://tailscale.com/install.sh -o ~/tailscale-install.sh
less ~/tailscale-install.sh                 # q to quit. Look for: the OS detection, "apt-get install tailscale", the pkgs.tailscale.com repo
sh ~/tailscale-install.sh                   # asks for the sudo password when it needs root
rm ~/tailscale-install.sh
```

- What it does on Ubuntu: detects the version (`resolute`), adds Tailscale's signing key in `/usr/share/keyrings/` and the repo in `/etc/apt/sources.list.d/tailscale.list`, then `apt-get install tailscale`. Updates come with `apt upgrade` from then on.
- Check:

```bash
apt policy tailscale                        # installed version, from pkgs.tailscale.com
cat /etc/apt/sources.list.d/tailscale.list
systemctl status tailscaled                 # active (running), enabled
```

Log the Dell in:

```bash
sudo tailscale up
```

- It prints `To authenticate, visit: https://login.tailscale.com/a/<code>`. Select the link in the SSH window on the Acer, copy, open in the Acer's browser, approve with the same account. Copy-paste from the Dell is one of the perks of SSH.
- The command finishes by itself once approved.

```bash
tailscale status                            # both devices: the Dell and the Acer
tailscale ip -4                             # the Dell's Tailscale IPv4, 100.x.y.z
ip addr show tailscale0                     # the new interface
sudo ss -tulpn | grep tailscaled            # tailscaled's own UDP port, 41641 by default
```

`tailscale status` columns: Tailscale IP, device name, account, OS, and state (`-` = idle, `active; direct <ip:port>` = talking directly, `active; relay "del"` = via a DERP relay).

#### Part 3: Firewall and SSH over the tailnet

UFW still drops everything that isn't SSH from `192.168.1.0/24`. Packets over Tailscale arrive on `tailscale0` from a `100.x` address, so they're dropped too. Tailscale doesn't add allow rules for UFW by itself ([tailscale issue #9084](https://github.com/tailscale/tailscale/issues/9084)). One rule, SSH only:

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'SSH over Tailscale'
sudo ufw status numbered
```

```text
[ 1] 22/tcp              ALLOW IN    192.168.1.0/24     # SSH from home LAN
[ 2] 22/tcp on tailscale0 ALLOW IN    Anywhere           # SSH over Tailscale
[ 3] 22/tcp (v6) on tailscale0 ALLOW IN Anywhere (v6)   # SSH over Tailscale
```

- `in on tailscale0` = only packets arriving through Tailscale. The Wi-Fi and the public IPv6 stay closed.
- Adding a rule can't lock me out. The LAN rule stays.
- Optional: `sudo ufw allow 41641/udp comment 'Tailscale direct'` helps direct connections from some networks. Usually not needed: hole punching works through the stateful firewall because the Dell sends first.

From the Acer (still at home):

```bash
tailscale ping atrocity-old-dell            # "pong from atrocity-old-dell (100.x.y.z) via 192.168.1.8:41641 in 5ms" = direct over the LAN
ssh atrocity@<dell-tailscale-ip>            # first time: fingerprint question again. Must be SHA256:uKb8...rXWE
```

Then a shortcut in the Acer's `~/.ssh/config` (Git Bash: `nano ~/.ssh/config`), next to `Host dell`:

```text
Host dell-ts
    HostName <dell-tailscale-ip>
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
```

- `ssh dell` = over the home Wi-Fi, `ssh dell-ts` = over Tailscale, works anywhere.
- The MagicDNS name (`atrocity-old-dell`) works as `HostName` too. The IP keeps working even if MagicDNS is switched off.
- The fingerprint question appears once per new name or address, because `known_hosts` stores keys by address. Same Dell, same `uKb8...rXWE`.

#### Part 4: The real test, away from home

1. Phone: switch on its mobile hotspot. Acer: disconnect from the home Wi-Fi, join the hotspot.
2. Acer, Git Bash:

```bash
ssh -o ConnectTimeout=8 dell     # times out: 192.168.1.8 doesn't exist on the phone's network
tailscale ping atrocity-old-dell # "via DERP(del)" (relay) or "via <public ip:port>" (direct, hole punched)
ssh dell-ts                      # logged in, from outside home
```

3. On the Dell (in that session): `echo $SSH_CONNECTION` → starts with the Acer's `100.x` Tailscale address, not `192.168.1.12`.
4. Back on the home Wi-Fi afterwards.

`tailscale netcheck` on either machine reports the NAT type, IPv4/IPv6 support and the nearest DERP relay with its latency. `MappingVariesByDestIP: true` = a harder NAT for hole punching, so relays are more likely.

#### Part 5: Server hygiene

1. Key expiry off for the Dell: `https://login.tailscale.com/admin/machines` → the Dell's `...` menu → Disable key expiry. Otherwise, after 180 days the Dell drops off the tailnet, and logging it back in needs someone at home. Leave expiry on for laptops (the Acer), which are easier to lose.
2. Survives a reboot:

```bash
systemctl is-enabled tailscaled             # enabled
sudo reboot
```

Acer, ~30 s later: `ssh dell-ts`. Then `tailscale status` on the Dell.

3. Keep it simple for now: no exit node, no subnet router, no Tailscale SSH, default ACLs (my devices only). Each can be added later on purpose.

Undo: `sudo tailscale down` (disconnect), `sudo tailscale logout` (leave the tailnet), `sudo apt purge tailscale` and `sudo rm /etc/apt/sources.list.d/tailscale.list` (uninstall), `sudo ufw delete` the tailscale0 rules, remove the device in the admin console.

Privacy for the notes: the tailnet name (`<something>.ts.net`), the account e-mail and login links stay out of the repo. Tailscale IPs only work inside my tailnet, but write them as `<dell-tailscale-ip>` anyway. See doubt #25.

#### My Lesson 7 results (Dec 19)

Parts 1–2: Tailscale 1.106.6 on both machines, same account. Admin console → Machines: `acer-alg` (Windows 11 26H2) and `atrocity-old-dell` (Linux 7.0.0-48-generic), both `Connected`.

Part 3, firewall (Dell):

```text
[ 1] 22/tcp                     ALLOW IN    192.168.1.0/24             # SSH from home LAN
[ 2] 22/tcp on tailscale0       ALLOW IN    Anywhere                   # SSH over Tailscale
[ 3] 22/tcp (v6) on tailscale0  ALLOW IN    Anywhere (v6)              # SSH over Tailscale
```

- One command gave two rules: UFW adds the IPv6 copy itself (`IPV6=yes`).

Wrong machine again: `tailscale ping atrocity-old-dell` on the Dell → `<dell-tailscale-ip> is local Tailscale IP` (the Dell pinging itself). `ssh atrocity@<dell-tailscale-ip>` on the Dell → `Could not resolve hostname \302\203100...`: the invisible pasted character (U+0083) again, glued to the address, so ssh read it as a host name. Both belong on the Acer.

Checked from the Acer by Kiro (read-only, nothing saved to `known_hosts`, no login):

```text
tailscale status
<acer-tailscale-ip>   acer-alg           <account>  windows  -
<dell-tailscale-ip>   atrocity-old-dell  <account>  linux    -
tailscale ping -c 3 <dell-tailscale-ip>
pong from atrocity-old-dell (<dell-tailscale-ip>) via 192.168.1.8:41641 in 80ms
ssh -v ... atrocity@<dell-tailscale-ip>
debug1: Server host key: ssh-ed25519 SHA256:uKb8/UQSTd2MrIOTEaXcDDhXXkNH7Lnf4pD57z/rXWE
debug1: Authentications that can continue: publickey
```

- `via 192.168.1.8:41641` = direct path: both machines are on the home Wi-Fi, so Tailscale found the LAN route, port 41641 = tailscaled's UDP port. No relay.
- 80 ms for the first pong includes setting up the WireGuard session. Repeat pings over the LAN should be a few ms.
- The `-` in the last column of `tailscale status` = idle (no traffic right then).
- Same host key fingerprint as over the Wi-Fi (`uKb8...rXWE`), and sshd offers only `publickey`. The Lesson 5 rule for `tailscale0` works.

First login from the Acer: `ssh atrocity@<dell-tailscale-ip>` → `Permission denied (publickey).`

- Cause: no key the Dell knows was offered. `~/.ssh/config` only has `Host dell`, and its `IdentityFile` applies only when I type `dell`. For a bare IP, ssh tries the default names (`id_rsa`, `id_ecdsa`, `id_ed25519`...). `id_ed25519_dell` isn't one of them, and the old `id_ed25519` isn't in `authorized_keys`.
- Check without connecting: `ssh -G <host>` prints the settings ssh would use, after reading the config. `ssh -G atrocity@<dell-tailscale-ip> | grep identityfile` → only default names. `ssh -G dell | grep identityfile` → `~/.ssh/id_ed25519_dell`.
- No fingerprint question this time: `known_hosts` already had the address. `ssh-keygen -l -F <dell-tailscale-ip>` → `SHA256:uKb8...rXWE`, the right Dell.
- Fix: `ssh -i ~/.ssh/id_ed25519_dell atrocity@<dell-tailscale-ip>` once, then the `Host dell-ts` block so `ssh dell-ts` picks the key by itself.
- Good sign: the firewall and the server did exactly their job. A wrong key gets refused over Tailscale too.

`ssh dell-ts` → `Could not resolve hostname dell-ts: Name or service not known`:

- Cause: the `Host dell-ts` block had never been saved. The Acer's `~/.ssh/config` (last changed Dec 8) only had `Host dell`. With no matching block, ssh treats the name as a real host name and asks DNS, which has never heard of it.
- The clue in the message: "resolve hostname" = ssh is looking up a name. A config block would have replaced the name with its `HostName` first.
- Check without connecting: `ssh -G dell-ts | grep hostname` → `hostname dell-ts` (no block) vs `hostname <dell-tailscale-ip>` (block found).
- Fix (Kiro, Dec 19, with a backup in `~/.ssh/config.bak`): appended the block. `ssh -G dell-ts` now shows the Tailscale IP, `atrocity` and `id_ed25519_dell`.
- In nano, the block only lands in the file after `Ctrl + O`, `Enter`. `Ctrl + X` alone asks to save, and `N` throws it away. Check afterwards with `cat ~/.ssh/config`.

Part 3 done (Dec 23): `ssh dell-ts` logs straight in.

Part 4, away from home (Acer on the phone's hotspot, Dec 22 19:51 UTC):

```text
ssh -o ConnectTimeout=8 dell
ssh: connect to host 192.168.1.8 port 22: Connection timed out
tailscale ping atrocity-old-dell
pong from atrocity-old-dell (<dell-tailscale-ip>) via [<dell-public-ipv6>]:41641 in 117ms
ssh dell-ts
Welcome to Ubuntu 26.04.1 LTS ...
Last login: ... from <acer-tailscale-ip>
```

- `ssh dell` timed out: `192.168.1.8` is a private address of the home Wi-Fi. On the phone's network nobody has it, so the packets went nowhere. Timed out (no answer), not refused.
- `via [<dell-public-ipv6>]:41641` = a direct connection, no DERP relay. The phone's mobile network has IPv6, and the Dell has its own public IPv6 address (Lesson 4). CGNAT only affects IPv4, so Tailscale took the IPv6 path straight to the Dell's tailscaled port.
- Why UFW let it in without a rule for 41641: hole punching. Both sides sent UDP to each other at the same moment. The Dell's outgoing packet created a connection-tracking entry, so the Acer's packets counted as replies. Stateful firewalls on both ends (UFW, the router's IPv6 firewall, the phone network) allow replies. Unsolicited traffic is still dropped.
- 117 ms = mobile network latency. The traffic is still WireGuard-encrypted end to end. The IPv6 address is only the road it travels on.
- The full IPv6 address in the output is built from the Wi-Fi MAC (EUI-64, Lesson 4), so it stays out of these notes.

Part 5 (Dec 23): key expiry disabled in the admin console, for both machines.

- Dell: right. It sits at home unattended, and an expired login would cut it off until someone logs it in again from home.
- Acer: a trade-off. With expiry on, a lost laptop drops off the tailnet by itself within 180 days, and re-login every 180 days is one browser click at the Acer. With it off, a lost laptop stays in the tailnet until I remove it in the admin console. My choice for now: off, with "remove the device" in the lost-laptop steps ([acer-security.md](acer-security.md), Fix 4). To switch it back: admin console → `acer-alg` → `...` → Enable key expiry.
- Reboot test: `sudo reboot` on the Dell, then `ssh dell-ts` from the Acer about 30 s later. tailscaled is `enabled`, so it reconnects by itself at boot.

### Phase 2 to-do list

Things already found that we'll handle here:

- [x] SSH server (installed since day one) and first login from the Acer: `ssh atrocity@192.168.1.11`
- [x] Give the Dell a fixed IP: `192.168.1.8` reserved for its Wi-Fi MAC in the router's Static DHCP page (Dec 8). It had moved twice (`.8` → `.11` → `.8`), and each move broke `ssh dell`.
- [x] Stop the laptop sleeping when the lid closes: `/etc/systemd/logind.conf.d/10-server-lid.conf` sets all three lid actions to `ignore` (Dec 10).
- [x] Fix the boot delay from the unplugged Ethernet port (netplan `optional: true`). Done early: boot ~2 min → ~4 s.
- [ ] The Wi-Fi password is saved in plain text in `/etc/netplan/*.yaml`. Never copy that file into this public repo, a chat or a screenshot. Show it with `sudo grep -v password` instead.
- [x] Ethernet `enp2s0` removed from netplan, and dracut's catch-all `zzzz-dracut-default.network` masked (fix for the apt wait-online timeout). So a plugged-in cable gets no IP until I add `enp2s0` back to netplan with `dhcp4: true`. Leave out `optional: true` if Ethernet becomes the main connection. With `optional: true` and no cable, the apt timeout comes back.

### Fix: boot delay from the unplugged Ethernet port

Cause (confirmed): `systemd-networkd-wait-online.service` is the slowest unit in `systemd-analyze blame`. Netplan tells it to wait for Ethernet `enp2s0`, but no cable is plugged in, so it waits until it times out.

Fix: mark `enp2s0` as `optional: true`. Boot then only waits for Wi-Fi. If a cable is plugged in later, Ethernet still works.

#### Editing files with nano

`nano` is a simple terminal text editor. The shortcuts are listed at the bottom of its screen (`^` = `Ctrl`).

| Key | What it does |
|---|---|
| Arrow keys | Move the cursor |
| `Ctrl + O`, then `Enter` | Save ("write Out") |
| `Ctrl + X` | Exit. Asks to save if there are unsaved changes. |
| `Ctrl + K` | Cut the current line |
| `Ctrl + U` | Paste |
| `Ctrl + W` | Search |
| `Alt + U` | Undo |

#### Steps

The file name differs between installs (`50-cloud-init.yaml`, `00-installer-config.yaml`, `90-...yaml`). Find mine first, then use that name in place of `<file>`.
On my Dell: `00-installer-config.yaml`. Wi-Fi may be in a separate file such as `00-installer-config-wifi.yaml`. Netplan reads every `.yaml` in the folder and merges them in alphabetical order.

```bash
ls -l /etc/netplan/                          # list the config files
sudo grep -l enp2s0 /etc/netplan/*.yaml      # which file mentions the Ethernet port
sudo cp /etc/netplan/<file>.yaml /etc/netplan/<file>.yaml.bak
sudo nano /etc/netplan/<file>.yaml
sudo netplan try
```

- `ls -l` shows the files as `-rw-------  root`: only root can read them, because they hold the Wi-Fi password. That's why `cat` and `grep` need `sudo`.
- `grep -l`: print only the names of files that contain the word, not the matching lines. So the Wi-Fi password never appears on screen.
- `*.yaml`: a wildcard, meaning every file ending in `.yaml` in that folder.
- Type paths with `Tab`: `sudo nano /etc/netplan/` then `Tab` fills in or lists the real file names, so no typos.
- `cp ... .bak` makes a backup first. Netplan only reads files ending in `.yaml`, so the `.bak` copy is ignored.
- In nano, add one line under `enp2s0`, lined up exactly with `dhcp4`:

```yaml
network:
  version: 2
  ethernets:
    enp2s0:
      dhcp4: true
      optional: true        # <- add this line
  wifis:
    wlp3s0:
      dhcp4: true
      access-points:
        "<wifi-name>":
          password: "<hidden>"
```

- YAML rules: spaces only (never `Tab`), and indentation decides the structure. One wrong space breaks the file.
- `sudo netplan generate`: checks the YAML and builds the config without applying it. No output = valid. An error names the line that's wrong.
- `sudo netplan try` applies the change and waits 120 seconds. Press `Enter` to keep it. If something breaks and you don't press Enter, it rolls back by itself.

The installer's version of my file (`00-installer-config.yaml`) puts `version: 2` at the bottom. The order of keys doesn't matter in YAML, only the indentation:

```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    enp2s0:
      dhcp4: true
      optional: true        # <- add this line
  version: 2
```

My actual file after the edit (name, MAC and password hidden):

```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    enp2s0:
      match:
        macaddress: <ethernet-mac>
      set-name: enp2s0
      optional: true
  version: 2
  wifis:
    wlp3s0:
      access-points:
        <wifi-name>:
          password: <hidden>
      dhcp4: true
```

- `match: macaddress:` applies this block to the card with that MAC address, whatever the kernel calls it.
- `set-name: enp2s0` then names that card `enp2s0`, so the name never changes.
- No `dhcp4: true` under `enp2s0`: if a cable is plugged in, the port comes up but never asks the router for an IP. Add `dhcp4: true` (lined up with `optional`) before using Ethernet.

Compare the backup with the current file, and view the file without showing the password:

```bash
sudo diff /etc/netplan/00-installer-config.yaml.bak /etc/netplan/00-installer-config.yaml
sudo grep -v password /etc/netplan/00-installer-config.yaml
```

- `diff old new`: prints only the lines that differ. `<` = only in the old file, `>` = only in the new one. No output = identical. Lines like `3c3` say which line numbers changed (`a` added, `d` deleted, `c` changed).
- `grep -v word`: print every line *except* those containing the word (`-v` = invert). Use it before pasting or screenshotting this file.

Check that it worked:

```bash
sudo reboot
systemd-analyze                         # total should be much lower
systemd-analyze blame | head -n 5       # wait-online should drop off the top
```

Undo, if needed: `sudo cp /etc/netplan/00-installer-config.yaml.bak /etc/netplan/00-installer-config.yaml`, then `sudo netplan apply`.

---

## Phase 3: Backend infrastructure

Goal: make the Dell a place where a Node.js backend really runs. Code arrives with Git, Node.js runs it, Nginx stands in front, PostgreSQL / MongoDB / Redis store data, and a process manager keeps it alive. Started Dec 23.

### Phase 3 plan

| Lesson | Topic | What I end up with |
|---|---|---|
| 1 | Git on the server | A deploy routine (`git pull`), rollback with tags, secrets kept out of Git |
| 2 | Node.js | A small API in `/srv/projects`, running on `127.0.0.1:3000`, reached through an SSH tunnel |
| 3 | Nginx | The API behind a reverse proxy on port 80 (plain HTTP, home network and Tailscale only) |
| 4 | PostgreSQL | A database and a user for the API, listening on `127.0.0.1` only |
| 5 | MongoDB | Installed with its RAM capped, same loopback-only rule |
| 6 | Redis | A cache / session store with a password, loopback only |
| 7 | PM2 | A process manager for the API, compared with the systemd unit from Phase 1 |

Rules for every lesson in this phase (they come from Phases 1 and 2):

- Install, then look. After each install run `sudo ss -tlnp`. A database must show `127.0.0.1:<port>`, never `0.0.0.0` or `*`.
- UFW stays on default-deny. A port is opened for one test and closed again, or never opened because Nginx or an SSH tunnel does the job.
- One user and one database per app. The app never connects as the database admin.
- Secrets (passwords, tokens) live in a `.env` file on the machine that uses them. Never in Git, never in these notes.
- Back up a config before editing it: `sudo cp file file.bak`.
- Not yet: HTTPS and a real domain (Phase 5), containers (Phase 4), CI/CD (Phase 6). Everything runs natively on Ubuntu first, so Phase 4 shows what Docker changes.

RAM check (budget table in "What this hardware can handle"): Node.js + Nginx + PostgreSQL + Redis + MongoDB add up to roughly 0.8 to 2.5 GB, on top of Ubuntu's 0.6 GB, out of the Dell's 8 GB. MongoDB is the one that needs a cap.

### Git basics: pushing this notebook to GitHub

Repo: https://github.com/Arsh-Coding/Linux--bltn-help

First-time setup (run once per repo):

```bash
git init
git add README.md linux-commands.md linux-doubts.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Arsh-Coding/Linux--bltn-help.git
git push -u origin main
```

| Command | What it does |
|---|---|
| `git init` | Turns the current folder into a Git repository (creates a hidden `.git` folder that stores history). |
| `git add <files>` | Stages files: marks them to be included in the next commit. Naming files avoids committing things by accident. |
| `git commit -m "msg"` | Saves a snapshot of the staged files with a message. Local only, nothing is uploaded yet. |
| `git branch -M main` | Renames the current branch to `main` (GitHub's default name). |
| `git remote add origin <url>` | Saves the GitHub repo URL under the nickname `origin`. |
| `git push -u origin main` | Uploads commits to GitHub. `-u` remembers `origin main`, so next time plain `git push` is enough. |

Every update after that:

```bash
git status                                   # what changed?
git add linux-commands.md linux-doubts.md    # stage the changed files
git commit -m "Add notes on <topic>"         # snapshot
git push                                     # upload
```

One-time identity setup, if `git commit` says "Author identity unknown":

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Lesson 1: Git on the server

Goal: know exactly how code gets from the Acer to the Dell, safely and repeatably. The rule for the server: I never write code on the Dell, I only pull what I pushed from the Acer. The practice runs entirely on the Dell with three folders playing three roles, so there is no GitHub account, no key and nothing real to break.

```text
Acer (write code)               GitHub (origin)                Dell (run code)
  git push  ───────────────────>   repo   <───────────────────  git pull --ff-only
                                                                 restart the service
```

#### Definitions

| Term | Definition |
|---|---|
| Repository (repo) | A folder plus its full history, stored in a hidden `.git` folder. |
| Bare repository | A repo with history only and no working files (`git init --bare`). It is what GitHub keeps: a place to push to and pull from, not a place to edit. |
| Clone | A full copy of a repo with its history. It remembers where it came from as `origin`. |
| Remote / `origin` | The nickname Git stores for the repo URL (or path) a clone came from. |
| Fast-forward | A pull where my branch only has to move forward to newer commits. No merge, no new commit. |
| `git pull --ff-only` | A pull that does fast-forwards and nothing else. If the server's branch has commits GitHub doesn't, it stops with an error instead of creating a surprise merge commit. |
| Tag | A fixed name for one commit (`v1`). A branch moves with every commit, a tag stays. Tags mark "the version that was running". |
| Detached HEAD | Having a tag or commit checked out instead of a branch. Fine for running an old version. New commits made here belong to no branch. |
| `.gitignore` | A list of file patterns Git won't track (`node_modules/`, `.env`). It does not un-track a file that was already committed. |
| Deploy key | An SSH key pair for one repo. The public half goes into that repo's GitHub settings, the private half stays on the Dell. Read-only by default, so a stolen key can't change my code. Part 6. |

Git reads settings from three files. The most specific one wins:

| Level | File | Used for |
|---|---|---|
| system | `/etc/gitconfig` | Every user on the machine (rarely used) |
| global | `~/.gitconfig` | Everything I do as this user (`git config --global ...`) |
| local | `<repo>/.git/config` | One repo only (`git config ...` with no flag, inside the repo) |

#### Part 0: Dell updates before Phase 3

Every Phase 3 lesson installs packages, so start from an up-to-date system. The list was 39 updates (6 security) on Dec 23. The steps follow Phase 1's apt lessons.

```bash
sudo apt update                       # refresh the package lists
apt list --upgradable                 # read what will change (| less if it's long)
sudo apt upgrade                      # asks Y/n, read the summary first
cat /var/run/reboot-required.pkgs     # "No such file" = no reboot needed. A list of packages = reboot
```

- `apt list --upgradable` only knows about updates after `apt update` has run, so the order matters.
- `/var/run/reboot-required` and `.pkgs` appear only when an update replaced something that is already running, such as the kernel. `uname -r` shows the old kernel until I reboot (Assignment 1).
- While `apt upgrade` runs, a text screen may ask which services to restart (`needrestart`). The pre-selected defaults are fine: press `Tab` to reach `<Ok>`, then `Enter`. An open SSH session is not cut off.
- If a reboot is needed: `sudo reboot`, wait ~30 s, then `ssh dell` (home Wi-Fi) or `ssh dell-ts` (anywhere).

#### Part 1: Look first (read-only)

```bash
git --version
which git
git config --list --show-origin
```

- `which git` prints where the program is (`/usr/bin/git`). No output means it isn't installed: `sudo apt install git`.
- `git config --list` prints every setting Git can see. `--show-origin` puts the file name in front of each line, so I can tell which of the three levels it came from.
- A fresh Dell may print nothing for the third command. That means no settings exist yet, which is fine.

#### Part 2: Practice setup (three folders on the Dell)

Build a practice deployment: a bare repo (plays GitHub), a dev copy (plays the Acer), and a deployment copy (plays the real server).

```bash
mkdir -p ~/lab/git
cd ~/lab/git
git init --bare origin.git                    # the central repo, no working files
git clone origin.git acer-copy                # the dev copy
git clone origin.git server-copy              # the deployment copy
ls -ld ~/lab/git/*                            # three folders
```

- `git init --bare`: creates only the `.git` internals, no working files. This is what GitHub has. You push to it and pull from it, never edit it directly.
- `git clone <source> <name>`: copies the repo. `origin.git` is a local path here (not `https://`), which is fine for practice.
- Each clone remembers its source as `origin`:

```bash
cd ~/lab/git/acer-copy
git remote -v                                 # origin	/home/atrocity/lab/git/origin.git (fetch/push)
```

Create the first file in the "Acer" copy:

```bash
cd ~/lab/git/acer-copy
echo "# Practice deployment" > README.md
git add README.md
git commit -m "Initial commit"
git push                                      # uploads to origin.git
```

Pull it on the "server":

```bash
cd ~/lab/git/server-copy
git pull
ls                                            # README.md appeared
cat README.md
```

- `git pull` = fetch commits from `origin` and merge them into the current branch. Here it's a fast-forward: `server-copy` has no commits, so it just moves forward to match `acer-copy`.
- Both copies now have the same commit. Check with `git log --oneline | head -n 1` in each.

#### Part 3: Deploy workflow (safe pull, tags for rollback)

The workflow:

```text
acer-copy (dev)         origin.git          server-copy (deploy)
  edit files               (bare)              only pull, never edit
  git add, commit
  git push       ───────>  holds history  <──── git pull --ff-only
                                                 npm install (later)
                                                 systemctl restart app
```

In `acer-copy`, create version 1:

```bash
cd ~/lab/git/acer-copy
echo "v1 feature" >> README.md
git add README.md
git commit -m "Add v1 feature"
git tag v1.0                                  # mark this commit
git push
git push --tags                               # tags don't push by default
```

Deploy on the "server":

```bash
cd ~/lab/git/server-copy
git pull --ff-only                            # safe pull: fails if merge needed
cat README.md                                 # v1 feature is there
git tag                                       # v1.0 listed
```

- `git pull --ff-only`: only fast-forward (move forward), never merge. If `server-copy` has commits `origin.git` doesn't, it refuses with `fatal: Not possible to fast-forward, aborting.` That's the safety: a server should never have its own commits, only what was pushed from dev. Part 5 shows what happens when it does.
- Tags mark versions: `v1.0` = "this is what was deployed and working". Rollback = check out that tag.

Add v2 in `acer-copy`:

```bash
cd ~/lab/git/acer-copy
echo "v2 improvement" >> README.md
git add README.md
git commit -m "Add v2 improvement"
git tag v2.0
git push
git push --tags
```

Deploy v2:

```bash
cd ~/lab/git/server-copy
git pull --ff-only
cat README.md                                 # both v1 and v2 lines
```

#### Part 4: Roll back to a tag

Something broke in v2. Go back to v1:

```bash
cd ~/lab/git/server-copy
git tag                                       # v1.0 and v2.0 listed
git switch --detach v1.0                      # check out the tag (detached HEAD)
cat README.md                                 # only the v1 line, v2 is gone
git log --oneline | head -n 3                 # HEAD is at the v1.0 commit
```

- Detached HEAD: not on a branch, on a commit or tag directly. Fine for running an old version. The warning `You are in 'detached HEAD' state` is expected.
- In the real setup (Phase 3 Lesson 2+), this is where the app gets restarted from the rollback version.

Back to the latest:

```bash
git switch main                               # or git checkout main
cat README.md                                 # v2 is back
```

- Detached HEAD doesn't lose commits. The branch (`main`) still points at v2. We just looked at v1 for a moment.

#### Part 5: Why the server should never have its own commits

The lesson: a server that makes commits breaks `git pull --ff-only`. That's why deploy keys (Part 6) are read-only: they enforce "pull only, never push".

Simulate an accidental commit on the server:

```bash
cd ~/lab/git/server-copy
echo "oops, edited on the server" >> README.md
git add README.md
git commit -m "Accidental server commit"
git log --oneline | head -n 3                 # the oops commit is at the top
```

Now in `acer-copy`, make another change:

```bash
cd ~/lab/git/acer-copy
echo "v3 from dev" >> README.md
git add README.md
git commit -m "v3 feature"
git push
```

Try to pull it on the server:

```bash
cd ~/lab/git/server-copy
git pull --ff-only
# fatal: Not possible to fast-forward, aborting.
```

What happened:

```text
origin.git:  v1 ─── v2 ─── v3 (from acer-copy)
                     │
server-copy: v1 ─── v2 ─── oops (server's own commit)
```

`server-copy` and `origin.git` have diverged. Git can't fast-forward: it would need a merge commit, and `--ff-only` refuses. The fix: throw the server's commit away.

```bash
git fetch                                     # download origin's commits without merging
git reset --hard origin/main                  # move main to match origin, discarding the oops commit
git log --oneline | head -n 3                 # oops is gone, v3 is there
cat README.md                                 # v3 from dev
```

- `git reset --hard origin/main`: move the current branch to where `origin/main` is. `--hard` also throws away uncommitted changes in working files.
- Destructive: the oops commit is gone. That's the point: servers should deploy what dev pushed, not keep their own changes.
- In the real setup: the server never gets a chance to commit. It clones with a deploy key (read-only), and the deploy script only runs `git pull --ff-only` + `npm install` + restart. Code is written on the Acer, committed, pushed, then pulled on the Dell.

#### Part 6: GitHub deploy keys (later, with the real API)

A deploy key is an SSH key pair for one repo. The private key stays on the server, the public key goes into the repo's Settings → Deploy keys on GitHub. By default it's read-only: the server can `git pull`, but `git push` is refused.

Steps for the real API (Lesson 2):

1. On the Dell, make a key: `ssh-keygen -t ed25519 -f ~/.ssh/deploy_api -C "dell-deploy-api"` (no passphrase for unattended deploys).
2. Add the public key to GitHub: repo Settings → Deploy keys → Add. Title: `dell`, Key: paste `~/.ssh/deploy_api.pub`, "Allow write access" unchecked.
3. Tell Git to use it: in the clone folder's `.git/config`, change the remote URL from `https://` to `git@github.com:user/repo.git`, and add a `core.sshCommand` setting naming the key.

Or use a `.ssh/config` block:

```text
Host github-deploy
    HostName github.com
    User git
    IdentityFile ~/.ssh/deploy_api
```

Then clone with: `git clone github-deploy:user/repo.git`.

The deploy script runs `git pull --ff-only` as usual. If someone tries to `git push` from the server, GitHub refuses: `ERROR: deploy key does not have push access`.

Clean up the practice folders when done:

```bash
rm -rf ~/lab/git
```

### Lesson 2: Node.js (small Express API)

Goal: a working API on the Dell at `127.0.0.1:3000`, reached from the Acer through an SSH tunnel. No UFW rule opened yet, Nginx in Lesson 3.

#### Definitions

| Term | Definition |
|---|---|
| Node.js | A JavaScript runtime built on Chrome's V8 engine. Runs JavaScript outside the browser, on the server. |
| npm | Node Package Manager: installs libraries (packages) from `npmjs.com`. Comes with Node.js. |
| `package.json` | The project file: name, version, dependencies, scripts. Created by `npm init`. |
| `package-lock.json` | Exact versions of every installed package and its dependencies. Auto-generated, commit it to Git. |
| `node_modules/` | The folder npm installs packages into. Never commit it (too big, easy to recreate with `npm install`). |
| Express | The most popular Node.js web framework. Minimal and flexible. |
| Middleware | Functions that process requests before they reach the route handlers. Example: `express.json()` parses JSON bodies. |
| Route | A path + HTTP method pair, like `GET /api/users`. The handler function runs when that route is hit. |
| Listening address | `127.0.0.1` = only this machine (the inside door). `0.0.0.0` = every address, reachable from the network. Always use `127.0.0.1` until Nginx (Lesson 3) or a firewall rule is in place. |
| Port | A number 0–65535. Well-known ports (0–1023) need root. Convention for Node dev: 3000, 3001, 8080. Production: behind Nginx on 80/443. |

The two Node.js versions:

| Version | On the Dell | On the Acer |
|---|---|---|
| Installed | v22.22.1 (from `apt`) | v24.21.0 (from `nodejs.org`) |
| Why different | Ubuntu ships a stable but older Node. Fine for the server. | The Acer has the latest for development. |
| Compatibility | JavaScript itself is backward-compatible. If the Acer code runs on Dell's Node, it's fine. Packages might need adjustment. |

#### Part 0: Look first (Node.js and npm are already installed on the Dell since the Phase 3 updates)

```bash
node --version                    # v22.22.1
npm --version                     # 9.2.0
which node                        # /usr/bin/node
which npm                         # /usr/bin/npm
```

- If `command not found`: `sudo apt install nodejs npm`.
- npm's version often lags behind Node's. It's fine.

#### Part 1: Create the project (on the Acer, in `acer-copy`)

The setup from Lesson 1:

```text
Acer machine       GitHub              Dell
  acer-copy  ──>  origin repo  <──  server-copy
  (I edit here)   (I push here)      (only pulls)
```

For the practice, we're working entirely on the Dell in the `~/lab/git` folders from Lesson 1. The "Acer copy" is `~/lab/git/acer-copy`.

```bash
cd ~/lab/git/acer-copy
npm init -y                               # create package.json with defaults
ls                                        # package.json appeared
cat package.json
```

- `npm init -y`: the `-y` answers "yes" to every question, using sensible defaults. Without `-y`, it asks for name, version, description, entry point, etc.
- `package.json` is a JSON file. Human-readable, but strict about commas and quotes.

Install Express:

```bash
npm install express
ls                                        # node_modules/ and package-lock.json appeared
cat package.json                          # "dependencies": { "express": "^4.21.0" }
ls node_modules | wc -l                   # ~60 packages (Express plus everything it needs)
```

- `npm install <package>`: downloads the package and its dependencies into `node_modules/`, updates `package.json` and `package-lock.json`.
- `^4.21.0`: the caret means "4.21.0 or any newer 4.x.y version". npm only updates within that range. Breaking changes wait for 5.0.0.
- `node_modules/` is huge (10–100 MB for a small project). Never commit it. Add to `.gitignore`.

Create `.gitignore`:

```bash
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore
git add .gitignore
git status                                # node_modules/ not listed (ignored)
```

#### Part 2: Write the API

Create `app.js`:

```bash
nano app.js
```

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;
const HOST = process.env.HOST || '127.0.0.1';

// Middleware: parse JSON request bodies
app.use(express.json());

// Routes
app.get('/', (req, res) => {
  res.json({
    message: 'Hello from the Dell API',
    version: '1.0',
    timestamp: new Date().toISOString()
  });
});

app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok' });
});

app.get('/api/info', (req, res) => {
  res.json({
    hostname: require('os').hostname(),
    uptime: process.uptime(),
    nodeVersion: process.version
  });
});

// 404 handler (must be last)
app.use((req, res) => {
  res.status(404).json({ error: 'Not found', path: req.path });
});

// Start server
app.listen(PORT, HOST, () => {
  console.log(`API running on http://${HOST}:${PORT}`);
  console.log(`Try: curl http://${HOST}:${PORT}`);
});
```

- `require('express')`: loads the Express module from `node_modules/`.
- `app.use()`: registers middleware or routes.
- `app.get(path, handler)`: a route. Handler gets `(req, res)` for the request and response.
- `res.json(data)`: sends JSON with the right `Content-Type` header.
- `app.listen(port, host, callback)`: starts the HTTP server. The callback runs once it's listening.
- `HOST` from an environment variable: I can change it without editing code. Nginx doesn't need that: it runs on the same machine, so the API stays on `127.0.0.1`.

#### Part 3: Test locally (on the "Acer", which is still the Dell here)

```bash
node app.js
# API running on http://127.0.0.1:3000
# (leave it running)
```

In a second SSH window (`ssh dell` from the Acer again):

```bash
curl http://127.0.0.1:3000
# {"message":"Hello from the Dell API","version":"1.0","timestamp":"..."}

curl http://127.0.0.1:3000/health
# {"status":"ok"}

curl http://127.0.0.1:3000/api/info
# {"hostname":"atrocity-old-dell","uptime":123.456,"nodeVersion":"v22.22.1"}

curl http://127.0.0.1:3000/nosuchroute
# {"error":"Not found","path":"/nosuchroute"}
```

- If `Connection refused`: the first window exited (crashed, or you pressed `Ctrl + C`). Restart `node app.js`.
- If `Connection timed out`: you're testing from the Acer, not from the Dell. The inside door (`127.0.0.1`) is unreachable from the network. That's the point. Test through the tunnel (Part 5).

Stop the server: `Ctrl + C` in the first window.

Check it's not listening anymore:

```bash
sudo ss -tlnp | grep 3000             # no output = nothing on port 3000
curl http://127.0.0.1:3000            # Connection refused
```

#### Part 4: Commit and push (Git workflow from Lesson 1)

```bash
cd ~/lab/git/acer-copy
git add -A                                    # stage everything (package.json, app.js, .gitignore, package-lock.json)
git status                                    # node_modules/ not listed (ignored), .env not there yet
git commit -m "Add Express API v1.0"
git tag v1.0
git push
git push --tags
```

- `git add -A`: stages all changes (new, modified, deleted). Shortcut for "everything I just did".
- `package-lock.json` goes into Git. It locks the exact versions, so `npm install` on the server installs the same ones.
- `node_modules/` doesn't go into Git. The server recreates it with `npm install`.

#### Part 5: Deploy on the "server" (pull and install)

```bash
cd ~/lab/git/server-copy
git pull --ff-only
ls                                            # app.js, package.json, package-lock.json, .gitignore
cat package.json
npm install                                   # reads package-lock.json and installs exact versions
ls node_modules | wc -l                       # ~60 packages, same as the "Acer"
node app.js
# API running on http://127.0.0.1:3000
```

- `npm install` with no package name: installs everything listed in `package.json`, using the versions from `package-lock.json`.
- The first `npm install` on the server takes longer (downloads). Later ones are fast (cached).

#### Part 6: Test from the Acer through an SSH tunnel

The API listens on `127.0.0.1:3000` on the Dell. The Acer can't reach it directly (UFW blocks, and `127.0.0.1` is the inside door anyway). Solution: SSH tunnel (Phase 2 Lesson 6).

On the Dell, `node app.js` should be running in one window.

On the Acer, open Git Bash:

```bash
ssh -N -L 3000:127.0.0.1:3000 dell
# no output, no prompt: the tunnel is open. Leave it running.
```

In another Git Bash window on the Acer:

```bash
curl http://localhost:3000
# {"message":"Hello from the Dell API",...}

curl http://localhost:3000/health
# {"status":"ok"}

curl http://localhost:3000/api/info
# {"hostname":"atrocity-old-dell",...}
```

Or open a browser on the Acer: `http://localhost:3000`. The Dell's API, in the Acer's browser.

How the tunnel works:

```text
Acer browser/curl  →  localhost:3000  →  ssh tunnel over port 22  →  Dell sshd  →  127.0.0.1:3000  →  Node.js
```

The API only ever sees connections from `127.0.0.1` (the Dell's loopback). To the API, it looks like a local request, but the tunnel carried it from the Acer.

Stop the tunnel: `Ctrl + C` in the `ssh -N -L` window.
Stop the API: `Ctrl + C` in the `node app.js` window on the Dell.

#### Part 7: Environment variables (optional, for later)

Create `.env` in `acer-copy` (this file never goes to Git):

```bash
cd ~/lab/git/acer-copy
nano .env
```

```
PORT=3000
HOST=127.0.0.1
NODE_ENV=development
```

Install `dotenv`:

```bash
npm install dotenv
```

Update `app.js` (add at the very top, before any other code):

```javascript
require('dotenv').config();
```

Then `process.env.PORT` reads from `.env` if it exists, or the system environment if not.

Test:

```bash
node app.js                                   # still uses 127.0.0.1:3000 from .env
PORT=4000 node app.js                         # environment variable overrides .env
```

On the server, create its own `.env` with server-specific values (database URLs later). Never push `.env` to Git. The `.gitignore` line from Part 1 blocks it.

Commit the dotenv dependency:

```bash
git add package.json package-lock.json app.js
git commit -m "Add dotenv support"
git push
```

Deploy on the server:

```bash
cd ~/lab/git/server-copy
git pull --ff-only
npm install                                   # installs dotenv
# create .env here with server-specific values (or just rely on defaults for now)
node app.js
```

#### What we built

- A working Express API on `127.0.0.1:3000`
- JSON responses, routes, 404 handling
- Deployed via `git pull` + `npm install`
- Tested from the Acer through an SSH tunnel
- Environment variables in `.env` (never committed)
- Ready for Nginx (Lesson 3)

The API isn't production-ready yet:
- Runs in one terminal, dies if the window closes
- No process manager (Lesson 7: PM2 or systemd)
- No reverse proxy (Lesson 3: Nginx)
- No HTTPS (Phase 5)
- No logging beyond `console.log` (Phase 6: proper logs)

But it's real code, running on the server, reachable through the tunnel. The foundation for the rest of Phase 3.

#### My Lesson 2 results

| Part | What | Result |
|---|---|---|
| 0 | Node.js and npm check | Done |
| 1 | Project setup | Done |
| 2 | Express, `app.js`, `.gitignore` | Done |
| 3 | Local `curl` test | Done |
| 4 | Commit, tag, push | Done |
| 5 | Pull and install on the "server" | Done |
| 6 | SSH tunnel from the Acer | Done |
| 7 | `.env` preview | Done |

### Lesson 3: Nginx (reverse proxy)

Goal: put Nginx in front of the API on port 80, so the API stays on `127.0.0.1:3000` (the inside door) while Nginx answers on `0.0.0.0:80` (the outside door). Open port 80 in UFW for the home LAN only. Test from the Acer without a tunnel.

#### Definitions

| Term | Definition |
|---|---|
| Reverse proxy | Sits in front of servers and forwards requests to them. Clients only talk to the proxy. |
| Upstream / Backend | The server behind the proxy. Here: Node.js on `127.0.0.1:3000`. |
| Virtual host | One web server, many sites. Nginx picks the site by the `Host` header or the `server_name`. |
| Server block | Nginx's config for one site. Like Apache's `<VirtualHost>`. Stored in `/etc/nginx/sites-available/`. |
| `sites-available` / `sites-enabled` | Available = all site configs. Enabled = active ones (symlinks into `sites-enabled`). Nginx only reads `sites-enabled`. |
| `proxy_pass` | The directive that forwards requests to an upstream. Example: `proxy_pass http://127.0.0.1:3000;` |
| `X-Forwarded-For` | A header the proxy adds with the real client's IP. Without it, the app only sees `127.0.0.1`. |
| `X-Forwarded-Proto` | The original protocol (`http` or `https`). The app needs it to build correct links. |
| TLS termination | The proxy handles HTTPS (certificates, encryption). The app behind it speaks plain HTTP on localhost. Done in Phase 5. |

Why Nginx:

```text
Before Nginx:                   With Nginx:
Client → Node.js :3000          Client → Nginx :80 → Node.js :3000 (loopback only)

Problems:                       Gains:
- Port 3000 open to network     - Only port 80 open
- No HTTPS                      - TLS termination (Phase 5)
- One app per port              - Multiple apps, one IP/port (virtual hosts)
- No rate limiting              - Rate limits, caching, compression
- If Node crashes, raw error    - Nginx serves an error page
```

The setup:

```text
           Wi-Fi (192.168.1.0/24) or Tailscale
                       |
                 UFW: port 80 open
                       |
              Nginx on 0.0.0.0:80
         server_name _;  (accept any name)
                       |
            proxy_pass to 127.0.0.1:3000
                       |
              Node.js API (inside door)
```

#### Part 0: Install Nginx

```bash
sudo apt update
sudo apt install nginx
nginx -v                                      # nginx version: nginx/1.26.x
systemctl status nginx                        # active (running)
sudo ss -tlnp | grep nginx                    # listening on 0.0.0.0:80 and [::]:80
curl -I http://localhost                      # HTTP/1.1 200 OK, Server: nginx/...
```

- Nginx starts automatically after install. The default page is served from `/var/www/html/`.
- `0.0.0.0:80` and `[::]:80` = IPv4 and IPv6, every address, port 80. That's the outside door.
- If port 80 is already taken (another web server): `ss -tlnp | grep ':80'` to see what, then stop it or pick another port.

#### Part 1: Understand the config structure

```bash
ls /etc/nginx/
ls /etc/nginx/sites-available/
ls -l /etc/nginx/sites-enabled/
cat /etc/nginx/nginx.conf | grep -v '^#' | grep -v '^$'    # the main config, comments and blank lines removed
cat /etc/nginx/sites-available/default | less
```

- `/etc/nginx/nginx.conf`: the main config. It includes `/etc/nginx/sites-enabled/*` near the end.
- `/etc/nginx/sites-available/default`: the default site. It serves `/var/www/html/` on port 80.
- `/etc/nginx/sites-enabled/default`: a symlink to `../sites-available/default`. That's what makes it active.

Key lines in `nginx.conf`:

| Line | Meaning |
|---|---|
| `user www-data;` | Nginx worker processes run as this user (not root). |
| `worker_processes auto;` | One worker per CPU core. |
| `include /etc/nginx/sites-enabled/*;` | Load every file in `sites-enabled` (the active sites). |

Default site structure:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/html;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

- `server { }`: a server block = one virtual host.
- `listen 80 default_server`: the first site Nginx checks. It catches requests that don't match any other `server_name`.
- `server_name _;`: accept any `Host` header.
- `location / { }`: matches every path. `try_files` looks for a file, then a directory, then returns 404.

#### Part 2: Create the proxy config

Disable the default site:

```bash
sudo rm /etc/nginx/sites-enabled/default
# keep the file in sites-available, just unlink it from sites-enabled
```

Create the API config:

```bash
sudo nano /etc/nginx/sites-available/api
```

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name _;                # accept any name (later: api.example.com)

    access_log /var/log/nginx/api-access.log;
    error_log /var/log/nginx/api-error.log;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        
        # Pass request headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

#### Part 3: Enable the site

```bash
sudo ln -s /etc/nginx/sites-available/api /etc/nginx/sites-enabled/api
ls -l /etc/nginx/sites-enabled/                       # api -> /etc/nginx/sites-available/api
```

#### Part 4: Test and reload Nginx

```bash
sudo nginx -t                                         # test config: syntax ok, test successful
sudo systemctl reload nginx                           # apply without dropping connections
```

- `proxy_pass http://127.0.0.1:3000;`: forward every request to the Node.js API.
- `proxy_set_header`: passes the original request info. Without them, the API sees every request as coming from `127.0.0.1` with no original host name.
- `proxy_http_version 1.1`: the Node.js API speaks HTTP/1.1. Without this, Nginx defaults to 1.0.
- `nginx -t`: checks the syntax. Always run it before `reload` or `restart`.
- `systemctl reload nginx`: re-reads configs without stopping. Active connections stay open.

Start the API. In the `server-copy` folder (or `acer-copy`, they're both on the Dell here):

```bash
cd ~/lab/git/server-copy
node app.js
# API running on http://127.0.0.1:3000
# (leave it running)
```

Then test from the Dell, through Nginx. In another SSH window:

```bash
curl http://localhost
# {"message":"Hello from the Dell API",...}

curl http://localhost/health
# {"status":"ok"}

curl http://localhost/api/info
# {"hostname":"atrocity-old-dell",...}

curl -I http://localhost
# HTTP/1.1 200 OK
# Server: nginx/1.26.x
# Content-Type: application/json; charset=utf-8
```

- `http://localhost` = port 80 by default. Nginx answers, forwards to Node.js, returns the response.
- `Server: nginx/...`: Nginx inserted its own header. The client sees Nginx, not Node.js. That's the proxy's job: hide the backend.
- Compare to `curl -I http://127.0.0.1:3000`: there is no `Server:` line, and Express shows `X-Powered-By: Express`. Nginx isn't involved.

#### Part 5: Open port 80 in UFW (home LAN only)

Right now, only the Dell can reach Nginx (testing on `localhost`). Open it to the home Wi-Fi:

```bash
sudo ufw status numbered                              # only SSH from 192.168.1.0/24 and Tailscale
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp comment 'HTTP from home LAN'
sudo ufw status numbered
# [1] 22/tcp                     ALLOW IN    192.168.1.0/24   # SSH from home LAN
# [2] 22/tcp on tailscale0       ALLOW IN    Anywhere         # SSH over Tailscale
# [3] 80/tcp                     ALLOW IN    192.168.1.0/24   # HTTP from home LAN
# [4] 22/tcp (v6) on tailscale0  ALLOW IN    Anywhere (v6)    # SSH over Tailscale
```

- Port 80 is open only to the home Wi-Fi. The public internet (if it could reach the Dell, which CGNAT blocks) still can't.
- Tailscale doesn't have a rule for port 80 yet. Add it in Phase 5 when HTTPS is ready, or now for testing: `sudo ufw allow in on tailscale0 to any port 80 proto tcp comment 'HTTP over Tailscale'`.

#### Part 6: Test from the Acer (no tunnel needed)

On the Acer, Git Bash:

```bash
curl http://192.168.1.8
# {"message":"Hello from the Dell API",...}

curl http://192.168.1.8/health
# {"status":"ok"}

curl -I http://192.168.1.8
# HTTP/1.1 200 OK
# Server: nginx/1.26.x
```

Or open a browser on the Acer: `http://192.168.1.8`. The API, through Nginx, no tunnel.

Check the Dell's Nginx log:

```bash
sudo tail -n 5 /var/log/nginx/api-access.log
# 192.168.1.12 - - [...] "GET / HTTP/1.1" 200 ...
```

`192.168.1.12` = the Acer. Nginx sees the real client IP because it listens on the network. The API still sees `127.0.0.1` (Nginx's connection to it), but the `X-Forwarded-For` header holds `192.168.1.12`.

Prove it in Express (optional): log the headers in `app.js`:

```javascript
app.get('/', (req, res) => {
  console.log('Client IP:', req.ip);
  console.log('X-Forwarded-For:', req.headers['x-forwarded-for']);
  res.json({ message: 'Hello from the Dell API', ... });
});
```

Restart the API (`Ctrl + C`, then `node app.js`), then `curl http://192.168.1.8` from the Acer. The Dell terminal shows:

```text
Client IP: ::ffff:127.0.0.1
X-Forwarded-For: 192.168.1.12
```

- `req.ip` = Nginx's connection (loopback). The API never sees the real client.
- `req.headers['x-forwarded-for']` = the Acer. Nginx added it.
- In production, trust the proxy: `app.set('trust proxy', 1)` in Express, then `req.ip` reads `X-Forwarded-For`.

#### Part 7: Check the Nginx logs

```bash
sudo tail -n 5 /var/log/nginx/api-access.log    # one line per request
sudo tail -n 20 /var/log/nginx/api-error.log    # problems, e.g. the API not running
sudo tail -f /var/log/nginx/api-access.log      # follow live, Ctrl + C to stop
```

- Requests made on the Dell with `localhost` show `127.0.0.1` or `::1`. Requests from the Acer show `192.168.1.12`.
- `502 Bad Gateway` = Nginx is running but can't reach the API. Check that `node app.js` is running.

#### Part 8: Close port 80 (or write down why it stays open)

```bash
sudo ufw status numbered
sudo ufw delete allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw status numbered                        # the port 80 rule is gone
```

- If I added the Tailscale rule for port 80: `sudo ufw delete allow in on tailscale0 to any port 80 proto tcp`.
- Keeping it open instead? Write the reason in the results table.

#### What we built

- Nginx on port 80, forwarding to Node.js on `127.0.0.1:3000`
- The API stays on the inside door, only Nginx faces the network
- UFW allows port 80 from the home LAN (and optionally Tailscale)
- The Acer reaches the API at `http://192.168.1.8`, no tunnel needed
- Nginx hides the backend: clients see `Server: nginx`, not Node.js

Still to do:
- HTTPS with Let's Encrypt (Phase 5)
- Multiple apps behind one Nginx (virtual hosts with different `server_name`)
- Rate limiting, caching, compression (Phase 5)
- Run the API as a service (Lesson 7: PM2 or systemd)

The API is now reachable from the home network through a proper reverse proxy. The setup for Lesson 4 (databases) and beyond.

#### My Lesson 3 results

| Part | What | Result |
|---|---|---|
| 0 | Install Nginx | |
| 1 | Config structure | |
| 2 | Proxy config | |
| 3 | Enable the site | |
| 4 | Test and reload | |
| 5 | UFW port 80, home LAN | |
| 6 | Test from the Acer | |
| 7 | Logs | |
| 8 | Close port 80, or why not | |

---

## Troubleshooting log

### Screen is black after installing Ubuntu Server

Ubuntu Server has no desktop. A black screen with white text and a `login:` prompt is the normal working state.

- See `dell login:`? Type your username, Enter, then password (invisible), Enter.
- Boot messages covering the prompt? Press `Enter` to get a fresh `login:` line.
- Completely blank? Press any key (the console may have blanked). Then try `Ctrl + Alt + F2` to open a fresh terminal.

Status: solved. Logged in as `atrocity@atrocity-old-dell`.

### Root filesystem only uses half the SSD

- Problem: `lsblk` shows `sdb3` is 116 GB but `ubuntu-lv` (mounted at `/`) is only 58 GB.
- Cause: the Ubuntu installer only gives the root LV part of the volume group by default.
- Fix: `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` (see Assignment 2: Storage).
- Status: solved. `sudo vgs` shows `VFree 0`. `df -h /` went from `57G size, 47G avail` to `115G size, 102G avail`.

### `du` seems to run forever

- Cause 1: `| sort -h` can't sort until it has every line, so it prints nothing until `du` completely finishes. The screen looks frozen even while `du` is working.
- Cause 2: the old disk holds ~390 GB on a slow laptop HDD, through the NTFS driver. Adding up every file there can take many minutes.
- Cause 3: without `-x`, `du /` also walks into `/mnt/sda2..4` and counts all the old Windows files.
- Fix: `Ctrl + C` to stop. Drop `| sort -h` to see each folder as it finishes. Keep `-x` when scanning `/`. For big disks, use `ncdu`, which shows progress while it scans and lets you browse the results.

### Battery shows `discharging`

- Seen: `upower` showed 47% and `discharging`. About an hour later: 38%, draining at 5.3 W, `time to empty: 1.9 hours`.
- Likely cause: charger not plugged in. With the 75–80% charge limit it should charge whenever it's below 75%.
- Check: plug in, run `upower -b`, and `state` should change to `charging`. Confirm the adapter with `cat /sys/class/power_supply/AC/online` (1 = connected).
- If it's plugged in but `online` is 0: try another socket, reseat the cable, or check the adapter. Dell laptops can refuse non-Dell or damaged adapters.
- Why it matters: when the battery hits 0 the server just loses power, like pulling the plug. Running services and unsaved files can be damaged.
- Cause: the charger wasn't plugged in.
- Status: solved. Plugged in, `state` now shows `charging`. It will stop at 80% because of the charge limit.

### `cp: cannot stat '/etc/netplan/50-cloud-init.yaml': No such file or directory`

- Meaning: `stat` = look up a file's details. `cp` couldn't find the source file, so nothing was copied and nothing changed.
- Cause: the netplan file on my Dell has a different name. I copied the name from the notes instead of checking with `ls` first.
- Fix: `ls -l /etc/netplan/` to see the real name, and `sudo grep -l enp2s0 /etc/netplan/*.yaml` to find the file with the Ethernet config.
- Lesson: look before you act. Use `Tab` to complete paths, so you only ever type names that really exist.
- Status: solved. My Ethernet config is in `/etc/netplan/00-installer-config.yaml` (the name Ubuntu's server installer, "subiquity", uses).

### Deleted the SSH rule: `ssh dell` → `Connection timed out`

- Seen (Dec 18): Lesson 5, Part 4. Ran `sudo ufw delete 1` to remove the test rule, but rule 1 was SSH (the test rule was 2). Confirmed with `y`. Then stopped the `ufw-undo` safety timer. From the Acer: `ssh: connect to host 192.168.1.8 port 22: Connection timed out`.
- Why open sessions survived: UFW lets established connections continue. Only new connections hit the rules.
- Fix, from a session that's still open:

```bash
sudo ufw insert 1 allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH from home LAN'
sudo ufw status numbered       # [1] 22/tcp ..., [2] 5000/tcp ...
```

  Then a new Git Bash window on the Acer: `ssh dell`.
- No session left: open the lid, log in at the console, run the same `insert` command (or `sudo ufw disable`).
- Lessons:
  - `ufw delete` prints the rule it's about to delete. Read that line before `y`.
  - Keep the safety timer running until every change is tested from a new window, not just until the first test passes.
  - Run `ufw status numbered` right before every delete. Numbers shift.
- Status: solved (Dec 18). Ran `insert 1` from an SSH window that was still open, then `delete 2` (it printed `port 5000 ... nc test`). Final rules: only `[1] 22/tcp ALLOW IN 192.168.1.0/24`. Checked from the Acer: port 22 answers again (`publickey`), port 5000 times out.
- Why the open window saved me: it was connected before the rule was deleted, and UFW lets established connections continue. Keeping one session open during firewall changes is exactly for this.

### `bash: $'\302\203curl': command not found`, and a `>` prompt

- Seen (Dec 19, Git Bash on the Acer): pasted `curl -i "http://localhost:8080/?from=acer"`. It showed as `ccurl` and failed. Pressing `↑` and `Enter` repeated the same broken line.
- Meaning of `$'\302\203curl'`: bash prints names with unusual bytes in `$'...'` form, as octal numbers. `\302\203` = the two UTF-8 bytes of U+0083, an invisible control character. It came in with the paste, glued to the front of `curl`.
- Rule: `command not found` with `$'\...'` = a hidden character. Clear the line (`Ctrl + C`) and type the command by hand.
- The `>` after `curl -i "http://localhost:8080/`: an opening `"` with no closing one. bash waits for the rest of the command and shows its continuation prompt (PS2, `>`), same as PowerShell's `>>`. Everything typed there (`hello world`) becomes part of the string. `Ctrl + C` cancels.
- Avoid quotes and `?` when typing by hand: `curl -i http://localhost:8080/index.html`.

### Pasted text shows up as `[200~sudo ...~`

- Seen (Dec 18): `[200~sudo: command not found` and `^[[200~nc -l 5000`.
- Cause: bracketed paste. The terminal wraps pasted text in invisible markers (`ESC [200~` ... `ESC [201~`) so the shell knows it was pasted, not typed. When the shell isn't ready for them (just after `Ctrl + C`, or while a program owns the screen), the markers become part of the command.
- Fix: `Ctrl + C` to clear the line, paste again at a clean prompt. Or type the command.

### `Command 'powershell' not found, but can be installed with: sudo snap install powershell`

- Seen (Dec 12): Lesson 4, Part 3. Ran the Acer's test command (`powershell ... Test-NetConnection ...`) in the SSH window, so on the Dell.
- Cause: the wrong machine again (like the nano/sshd_config.d entry below). PowerShell is a Windows program. Ubuntu offers to install a Linux version, which isn't the point here. Don't install it.
- Fix: run Acer commands in a Git Bash window whose prompt is `ACER@Acer-Alg MINGW64`. Or use a command that exists on both: `curl -v telnet://192.168.1.8:5000`.
- Habit: before pasting, read the prompt.

### nano: `Error writing C:/Program Files/Git/etc/ssh/sshd_config.d/00-keys-only.conf: No such file or directory`

- Seen (Dec 8): Lesson 2, Step 6. The nano title bar showed `C:/Program Files/Git/etc/ssh/sshd_config.d/00-keys-only.conf`.
- Cause: ran in a Git Bash window on the Acer, not in the SSH session on the Dell. In Git Bash, `/etc` is Git's own folder, `C:\Program Files\Git\etc`. There's no `sshd_config.d` in it, so nothing could be saved.
- Nothing changed on either machine. Leave nano with `Ctrl + X`, then `N`.
- Fix: run Step 6 in the window whose prompt is `atrocity@atrocity-old-dell:~$`.
- Ways to tell where I am: the prompt (`ACER@... MINGW64` vs `atrocity@atrocity-old-dell`), nano's title bar (`C:/...` = Windows), `hostname`, `uname -a` (`MINGW64_NT...` vs `Linux atrocity-old-dell ...`).

### SSH asks for the key passphrase, then for the password anyway

- Seen (Dec 7): `Enter passphrase for key '/c/Users/ACER/.ssh/id_ed25519_dell':`, then `atrocity@192.168.1.8's password:`. Journal: `Accepted password`, not `Accepted publickey`.
- Checked: `ssh -v ... -i ~/.ssh/id_ed25519_dell.pub` with `BatchMode=yes` → `Server accepts key`. So `authorized_keys` and its permissions on the Dell were fine.
- Cause: the passphrase. Empty (`Enter`) = ssh skips the key without a message. Wrong = `Bad passphrase, try again`.
- Fix: test it with `ssh-keygen -y -f ~/.ssh/id_ed25519_dell`. Forgotten = new key + `ssh-copy-id` + delete the old line from `authorized_keys` (Lesson 2 in Git Bash).
- Lesson: `ssh -v` shows exactly where a login goes wrong. Find out which side fails before changing anything.
- Status: solved (Dec 8). Made a new key without a passphrase (`SHA256:cFDp...0Luk`) and installed it. Checked from the Acer: `Server accepts key`, and `ssh-keygen -y -P "" -f ~/.ssh/id_ed25519_dell` succeeds (`-P ""` = try an empty passphrase), so there's no passphrase.
- Trade-off of no passphrase: anyone who copies the file, or uses my unlocked Windows account, can log in to the Dell. OK for a home lab if the Acer is locked when I'm away (`Win + L`). Add one any time: `ssh-keygen -p -f ~/.ssh/id_ed25519_dell` (the key on the Dell doesn't change, only how it's stored on the Acer).
- Clean-up: the old key's line may still be in the Dell's `authorized_keys`. List them with `ssh-keygen -lf ~/.ssh/authorized_keys` and delete the `I9zc...` line.
- Key login confirmed (Dec 7, 20:14): `Accepted publickey for atrocity from 192.168.1.4 port 61491 ssh2: ED25519 SHA256:cFDp...0Luk`. The fingerprint in the log says exactly which key was used.
- `ssh-keygen -lf ~/.ssh/authorized_keys` showed both keys: `I9zc...` (line 1, old) and `cFDp...` (line 2, new). After two `nano` runs, the Dell still accepted the old key (checked from the Acer by offering its public half: `Server accepts key ... I9zc...`). So the line wasn't deleted or the file wasn't saved.
- Delete it in nano: open the file (cursor starts on line 1 = the old key), `Ctrl + K`, `Ctrl + O`, `Enter`, `Ctrl + X`. Check: `ssh-keygen -lf ~/.ssh/authorized_keys` → only `cFDp...`.
- `Ctrl + X` on an unsaved file asks `Save modified buffer?`. `N` throws the changes away. `Y`, then `Enter`, saves.

#### My Lesson 2 results (Dec 7, 20:30–20:33)

```text
Dell:  ssh-keygen -lf ~/.ssh/authorized_keys
       256 SHA256:cFDpTT/0VBoQc0OzrKdo7v8/HQXvB6pk4kAGk/A0Luk acer-to-dell (ED25519)     <- only the new key
Dell:  sudo nano /etc/ssh/sshd_config.d/00-keys-only.conf ; sudo sshd -t ; sudo systemctl reload ssh   (no output = OK)
Acer:  ssh dell                                         -> logged straight in
Dell:  ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password atrocity@192.168.1.8
       atrocity@192.168.1.8: Permission denied (publickey).
Acer:  ssh -v -o BatchMode=yes -o PreferredAuthentications=none atrocity@192.168.1.8 exit
       debug1: Authentications that can continue: publickey                         <- was "publickey,password"
```

- The password test ran inside the Dell session, so the Dell tested itself. Still a valid test: the answer comes from the server, and the server now offers one method only.
- `PreferredAuthentications=none` asks the server "which ways in do you offer?" without trying any. Handy to check a server's settings from outside.
- Confirm all three settings on the Dell: `sudo sshd -T | grep -Ei "^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin)"` → `no` for each.
- The Dell now accepts exactly one way in over the network: the key in `~/.ssh/id_ed25519_dell` on the Acer. Back-up way in: the Dell's own keyboard and screen.
- Leftover on the Acer: a stray, 1-byte `~/.ssh/authorized_keys` (from running `nano ~/.ssh/authorized_keys` in Git Bash). The Acer runs no SSH server, so it does nothing. Remove it in Git Bash: `rm ~/.ssh/authorized_keys`.
- `sudo sshd -T` (Dec 7): `permitrootlogin no`, `passwordauthentication no`, `kbdinteractiveauthentication no`. All three confirmed.

### Lesson 3: Headless

Goal: the Dell runs with the lid closed, no screen, no keyboard, always at the same address, and comes back by itself after a reboot.

#### Definitions

| Term | Definition |
|---|---|
| Headless | A computer run without a monitor, keyboard or mouse, managed only over the network |
| DHCP lease | The router lends an IP for a set time. The device renews it before it runs out. After a long gap (the Dell off for a day, the router restarted), it may get a different one. |
| DHCP pool | The range of addresses the router hands out, e.g. `192.168.1.2`–`192.168.1.254` |
| DHCP reservation | A rule in the router: "this MAC always gets this IP". The Dell still uses DHCP, nothing changes on it. Also called static lease, address reservation, DHCP binding. |
| Static IP | The device sets its own address and ignores DHCP. Must be outside the DHCP pool, or the router may hand the same address to someone else (an IP conflict). |
| MAC randomization | Some devices invent a new MAC per network for privacy. A reservation only works if the MAC stays the same. |
| systemd-logind | The service that manages logins, and also power keys and the lid switch |
| Suspend | Sleep: RAM stays powered, everything else stops. The network goes down, so a suspended server is offline. |

Reservation vs static IP:

| | DHCP reservation (my choice) | Static IP on the Dell |
|---|---|---|
| Set where | Router admin page | `/etc/netplan/` on the Dell |
| Risk | None on the Dell | A typo over SSH = Dell unreachable (use `netplan try`) |
| Gateway, DNS | Still from DHCP | Must be typed in by hand |
| Moving to another network | Works there too (plain DHCP) | Breaks until edited |
| Needs | Router admin access | Nothing |

#### Part 1: The Dell's MAC and lease (read-only)

```bash
ip link show wlp3s0                          # link/ether xx:xx:...  = the MAC
cat /sys/class/net/wlp3s0/addr_assign_type   # 0 = the card's permanent MAC, 3 = randomized
ip -4 addr show wlp3s0                       # inet 192.168.1.8/24 ... valid_lft <seconds> = lease time left
networkctl status wlp3s0 | grep -iE "address|gateway|dhcp"
```

- `networkctl status` also prints `Hardware Address` (the MAC) because `grep address` matches it. Blank it out before sharing.
- `addr_assign_type` `0` = the reservation can rely on this MAC. (Netplan + networkd don't randomize by default.)
- `valid_lft 86400sec` would mean a 24-hour lease. The Dell renews it halfway through.
- The MAC goes into the router form. It's fine to write down, but keep it out of the public repo.

My Part 1 results (Dec 10):

```text
cat /sys/class/net/wlp3s0/addr_assign_type   ->  0
ip -4 addr show wlp3s0
    inet 192.168.1.8/24 metric 600 brd 192.168.1.255 scope global dynamic wlp3s0
       valid_lft 86196sec preferred_lft 86196sec
```

- `0` = permanent MAC. The reservation can rely on it.
- The lease is 24 h (86,400 s). `86196` left = renewed 204 s (~3.5 min) earlier. `dynamic` = the address came from DHCP (a reservation is still DHCP).
- `preferred_lft` = how long the address stays the preferred one for new connections. With DHCP it's the same as `valid_lft`.

Test from the Acer (Dec 10), three days after the reservation:

```text
ping -n 4 192.168.1.8   ->  4 received, 0% loss, 9–39 ms, TTL=64
ssh dell                ->  logged straight in. Banner: IPv4 address for wlp3s0: 192.168.1.8, Users logged in: 0
```

- Fresh lease + no console login + load 0.63 = the Dell had probably just booted, asked for an address from scratch, and got `.8` again. Confirm: `uptime`.
- Acer → Dell = 9–39 ms, Dell → router = ~4 ms. Wi-Fi to Wi-Fi crosses the air twice (Acer → router → Dell). Steadily rising times can mean Wi-Fi power saving: `iw dev wlp3s0 get power_save`.
- The update count changed from "19, 18 security" to "19, 1 security": `unattended-upgrades` installs security fixes by itself every day. Its log: `/var/log/unattended-upgrades/unattended-upgrades.log`.

Restarted Lesson 3 (first attempt not finished). Before starting, from the Acer: `ping -n 2 192.168.1.8` → 2 replies, `TTL=64` (Linux), but ~180 ms. A LAN round trip should be a few ms (the Dell → router ping in Lesson 1 was ~4.5 ms). Suspect: Wi-Fi power saving on the Dell (the card naps and holds incoming packets until it wakes). Check with `iw dev wlp3s0 get power_save` (`iw` = the Wi-Fi configuration tool, read-only here).

My Part 1 results (MAC and DUID left out):

```text
addr_assign_type  ->  0
ip -4 addr        ->  inet 192.168.1.8/24 ... valid_lft 84814sec preferred_lft 84814sec
networkctl status wlp3s0
             Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)
             Gateway: 192.168.1.1
  IPv6 Address Generation Mode: eui64
     DHCPv4 Client ID: IAID:0x.../DUID
  Dec 08 15:57:39 ... wlp3s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired from 192.168.1.1
```

| Line | Meaning |
|---|---|
| `addr_assign_type 0` | The Wi-Fi card uses its permanent MAC. A reservation can rely on it. |
| `valid_lft 84814sec` | ~23.5 h left on the lease, so the router lends IPs for 24 h (86,400 s). The Dell asks to renew at the halfway point (12 h). |
| `preferred_lft` | How long the address is preferred for new connections. For DHCPv4 it's the same as `valid_lft`. |
| `DHCPv4 via 192.168.1.1` / `acquired from 192.168.1.1` | The router is both the DHCP server and the gateway. So the reservation goes in the router. |
| `DHCPv4 Client ID: IAID.../DUID` | How the Dell introduces itself to the DHCP server. systemd-networkd sends a DUID (an ID built from `/etc/machine-id`), not the MAC. Most home routers reserve by the MAC anyway, because every DHCP request also carries the MAC. |
| `IPv6 Address Generation Mode: eui64` | IPv6 addresses on this card are built from the MAC (see below). |

- Plan B if the reservation doesn't stick (Part 4 shows a different IP): the router may be matching the client ID, not the MAC. Fix: add `dhcp-identifier: mac` under `wlp3s0:` in netplan (same indent as `dhcp4`), then `sudo netplan try`. Not needed unless Part 4 fails.
- EUI-64: the last half of an IPv6 address is made from the MAC. Insert `ff:fe` in the middle of the MAC and flip one bit. Check without posting it: `ip -6 addr show wlp3s0 scope global`. `ff:fe` in the middle of the address = the MAC is inside my public IPv6 address, and every IPv6 website the Dell talks to can read it. Fix later (Lesson 4, public vs private IP): `ipv6-privacy: true` in netplan (temporary IPv6 addresses for outgoing connections).
- The DUID and IAID are not secrets, but they're stable unique IDs for this machine. Keep them out of the repo.

#### Part 2: Reserve `192.168.1.8` in the router (Acer)

1. Browser: `http://192.168.1.1`. Log in with the admin user and password, usually printed on a sticker on the router (not the Wi-Fi password).
2. Find the reservation page. Names vary by model: LAN → DHCP Server → Static/Reserved IP, "Address Reservation", "DHCP Binding", or a "Reserve" button in the connected-devices list.
3. Add: MAC = the Dell's Wi-Fi MAC, IP = `192.168.1.8`, name = `dell`. Save.
4. The DHCP clients list should now mark the Dell as static/reserved.

- Keeping `.8` (the current address) means nothing changes right now, so SSH doesn't drop.
- If the router insists the IP is outside its pool (or inside, some only allow one or the other), pick what it accepts, then update `HostName` in the Acer's `~/.ssh/config`.
- Still using the default admin password? Change it while I'm there. Anyone on the Wi-Fi can open that page.
- The real test is the reboot in Part 4.

My router (Dec 8): the page is called "Static DHCP" (tick "Activate Static DHCP", then "Add New Static Lease"). Fields: MAC address and IP only, no name field. Up to 8 entries. Changes need "Apply".

```text
#  Status  MAC Address        IP Address    Modify
1  (bulb)  <Dell Wi-Fi MAC>   192.168.1.8   edit / delete
```

- No name needed: the router matches on the MAC. The connected-devices list may still show `atrocity-old-dell`, because networkd sends the hostname in its DHCP request.
- Check the MAC typed in the router against `ip link show wlp3s0` (`link/ether`). Case and `-` vs `:` don't matter. One wrong character = the reservation never matches.
- Quick test without a reboot: `sudo networkctl renew wlp3s0`, then `ip -4 addr show wlp3s0`. Still `192.168.1.8`, and `valid_lft` back at the full lease time. A frozen SSH session = the Dell got a different IP, so recheck the MAC.

#### Part 3: Don't sleep when the lid closes (Dell)

See the current setting:

```bash
systemd-analyze cat-config systemd/logind.conf | grep -i lid
```

- `#HandleLidSwitch=suspend`: lines starting with `#` show the built-in default. Lid closed = suspend.
- `HandleLidSwitchExternalPower`: same, but on the charger. Unset = copies `HandleLidSwitch`.
- `HandleLidSwitchDocked`: with an external monitor or dock. Default `ignore`.

Override with a drop-in (same idea as `sshd_config.d`):

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/10-server-lid.conf
```

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

- `mkdir -p` first: the folder doesn't exist yet, and nano can't save into a missing folder.
- `ignore` = closing the lid does nothing. The screen still goes dark with the lid shut on most laptops.
- Check: `systemd-analyze cat-config systemd/logind.conf | grep -i lid` now lists my file and the three `ignore` lines.
- It takes effect when logind restarts. The reboot in Part 4 does that.

Optional, belt and braces: stop anything from ever putting the server to sleep.

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
systemctl status sleep.target            # Loaded: masked
```

Undo: `sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target`.

#### Part 4: The headless test

1. Reboot from SSH, and close the lid as soon as it goes down:

```bash
sudo reboot
```

2. On the Acer, wait ~30 s, then:

```bash
ping -n 4 192.168.1.8          # Git Bash uses Windows' ping: -n = count (Linux uses -c)
ssh dell
```

3. On the Dell, with the lid closed the whole time:

```bash
hostname -I                                              # 192.168.1.8 again
journalctl -b -u systemd-logind --no-pager | tail -n 5   # "Lid closed." with no "Suspending..." after it
uptime
paste <(cat /sys/class/thermal/thermal_zone*/type) <(cat /sys/class/thermal/thermal_zone*/temp)
```

- `paste a b`: put two lists side by side. `<(command)` = use a command's output as if it were a file.
- Temperatures are in millidegrees: `52000` = 52 °C. `x86_pkg_temp` = the CPU. Idle with the lid closed should stay well under 70 °C. Keyboard vents get blocked on some laptops, so check again after an hour.

Optional extras for an always-on laptop:
- BIOS (`F2` at the Dell logo): look for "AC Behavior → Wake on AC" (wording varies). After a long power cut drains the battery, the laptop turns itself back on when power returns.
- Wi-Fi power saving can add lag and drops: `iw dev wlp3s0 get power_save`. `on` = worth turning off later.

#### My Part 3–4 results (Dec 10)

```text
uptime  ->  17:31:42 up 5 min, 2 users
systemd-analyze cat-config systemd/logind.conf | grep -i lid
#HandleLidSwitch=suspend                         <- built-in defaults (commented out)
#HandleLidSwitchExternalPower=suspend
#HandleLidSwitchDocked=ignore
#LidSwitchIgnoreInhibited=yes
# /etc/systemd/logind.conf.d/10-server-lid.conf  <- my drop-in, read after the defaults
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
journalctl -b -u systemd-logind
17:27:00 Lid closed.
17:27:02 Lid opened.
17:27:48 New session '3' of user 'atrocity' with class 'user' and type 'tty'.   <- console login
17:28:13 Lid closed.                                                            <- no "Suspending..." after it
```

- Rebooted, got `192.168.1.8` again (reservation works), stayed up with the lid closed, reachable with `ssh dell`. Headless works.
- `cat-config` prints every file in the order systemd reads them. Later files win, so the drop-in overrides the defaults.
- `LidSwitchIgnoreInhibited=yes`: programs can't block the lid action. Irrelevant now that the action is `ignore`.
- `2 users` = the console session (tty) + my SSH session.
- logind session classes: `user` = a real login, `manager` = the `user@1000.service` that runs alongside my first session.

Temperatures (lid closed a few minutes, values in millidegrees):

| Sensor | What it is | Reading |
|---|---|---|
| `x86_pkg_temp` | The CPU package. The one to watch. | 31 °C |
| `B0D4` | The processor's thermal device as Dell's firmware (Intel DPTF) exposes it (PCI bus 0, device 4) | 29 °C |
| `pch_skylake` | The chipset (Platform Controller Hub) | 26 °C |
| `TMEM`, `SEN1`, `SEN2` | Board sensors named by Dell's firmware. `TMEM` is probably near the memory. | 28–36 °C |
| `acpitz` | A generic ACPI thermal zone from the firmware | 25 °C |
| `INT3400 Thermal` | Intel DPTF's manager device. Often a placeholder value. | 20 °C |

Re-check after a few hours closed. Idle under ~70 °C is fine.

Leaving the console logged in: session 3 (tty1) stayed open under the closed lid, so anyone opening it gets my shell. `exit` at the console before closing the lid, or end it from SSH: `loginctl list-sessions` (find the `tty1` one), then `sudo loginctl terminate-session <id>`.

### Lesson 4: Networking tools

Goal: see how traffic actually moves: names turned into addresses (DNS), which programs listen on which ports, TCP vs UDP, what the internet sees of my home, the path packets take, and web requests from the terminal. Every later phase (Nginx, databases, Docker, HTTPS) builds on this.

#### Definitions

| Term | Definition |
|---|---|
| DNS | Domain Name System: turns names (`google.com`) into IP addresses. The internet's phone book. |
| Resolver | The program that asks DNS servers on my behalf and caches answers. On the Dell: `systemd-resolved`, listening on `127.0.0.53`. |
| DNS server | Answers the questions. At home usually the router (`192.168.1.1`), which forwards to the ISP's servers. |
| Record types | `A` = IPv4 address, `AAAA` = IPv6, `CNAME` = alias for another name, `MX` = mail server, `NS` = which servers are in charge of the domain, `TXT` = free text (domain verification, email rules) |
| DNS TTL | How many seconds an answer may be cached. Not the same as ping's TTL (the hop counter). |
| Socket | One end of a conversation: IP + port + protocol |
| Listening | A program waiting for connections on a port |
| Well-known ports | 0–1023. Only root may open them on Linux. Why Nginx starts as root and Node dev servers use 3000. |
| Ephemeral port | The random high port a client picks for each connection. Linux: 32768–60999. Windows: 49152–65535 (the Acer's 53500, 61491 in my SSH logs). |
| ICMP | Network control messages: ping, "destination unreachable", "time exceeded" (traceroute uses that one) |
| Hop | One router along the path |
| CGNAT | Carrier-grade NAT: the ISP shares one public IPv4 address between many customers. The router's WAN address is then `100.64.0.0`–`100.127.255.255`. Port forwarding from the internet can't work. |
| HTTP / HTTPS | The web's protocol, port 80 / the same encrypted with TLS, port 443 |

TCP vs UDP:

| | TCP | UDP |
|---|---|---|
| Connection | Handshake first (SYN, SYN-ACK, ACK) | None: just send |
| Delivery | Guaranteed, in order, resent if lost | Best effort: may be lost or arrive out of order |
| Cost | More overhead, slower start | Light and fast |
| In `ss` | `LISTEN`, `ESTAB` | `UNCONN` (no connections exist) |
| Used by | SSH, HTTP/HTTPS, PostgreSQL, MongoDB, Redis | DNS lookups, DHCP, NTP (clock sync), video calls, games, HTTP/3 |

#### Part 1: The troubleshooting ladder

Test one layer at a time, from closest to furthest. The first step that fails is where the problem is.

```bash
ping -c 3 192.168.1.1        # 1. the router: is my local network OK?
ping -c 3 8.8.8.8            # 2. an internet address (Google's DNS): is the internet reachable?
ping -c 3 google.com         # 3. a name: does DNS work?
curl -I https://google.com   # 4. a real web request: does the service answer?
```

| First failure | Problem is |
|---|---|
| 1 | Wi-Fi or the LAN |
| 2 | The router or the ISP |
| 3 | DNS |
| 4 | The service itself, or a firewall on the way |

Some networks block ping (ICMP) while everything else works, so a failed ping alone isn't proof.

#### Part 2: DNS

```bash
cat /etc/resolv.conf           # nameserver 127.0.0.53 = "ask the local resolver"
ls -l /etc/resolv.conf         # a symlink into /run/systemd/resolve/
resolvectl status wlp3s0       # "Current DNS Server": where the resolver forwards to (from DHCP)
resolvectl query google.com    # look up a name through the resolver
getent hosts google.com        # the lookup every program uses (checks /etc/hosts first, then DNS)
cat /etc/hosts                 # local overrides: names that never reach DNS
```

`dig` (Domain Information Groper): the DNS debugging tool. It asks DNS directly and skips `/etc/hosts`, unlike `getent hosts`. If `command not found`: `sudo apt install bind9-dnsutils`. See doubt #22 in [linux-doubts.md](linux-doubts.md).

```bash
dig google.com                 # the full answer
dig google.com                 # again: much faster, and the TTL is lower (cached)
dig +short google.com AAAA     # IPv6 address
dig +short gmail.com MX        # mail servers
dig +short google.com NS       # the servers in charge of google.com
dig @1.1.1.1 google.com        # ask Cloudflare's DNS directly, skipping my resolver and router
dig +tcp google.com            # the same question over TCP instead of UDP
```

Reading `dig google.com`:

```text
;; ANSWER SECTION:
google.com.        300    IN    A    142.250.x.x
name               TTL    class type value
;; Query time: 21 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
```

- `status:` in the `HEADER` line: `NOERROR` = it worked, `NXDOMAIN` = the name doesn't exist, `SERVFAIL` = the DNS server had a problem.
- `IN` = internet class (practically always).
- `SERVER ... (UDP)` vs `(TCP)` with `+tcp`: DNS normally uses UDP port 53, TCP for large answers.
- The dot at the end of `google.com.` = the root of DNS. Every full name ends there.

#### Part 3: Ports and listening programs

```bash
sudo ss -tulpn                                   # t TCP, u UDP, l listening, p process, n numbers
sudo ss -tnp                                     # current TCP connections (no -l): my SSH session
grep -wE "22/tcp|53/udp|80/tcp|443/tcp" /etc/services   # the standard port-name list
cat /proc/sys/net/ipv4/ip_local_port_range       # Linux's ephemeral range: 32768 60999
```

Reading `ss -tulpn`:

| Column | Meaning |
|---|---|
| `Netid` | `tcp` or `udp` |
| `State` | `LISTEN` (TCP, waiting), `UNCONN` (UDP, open but no connections) |
| `Local Address:Port` | Where it listens. `0.0.0.0` / `[::]` / `*` = every address, reachable from the network. `127.0.0.1`, `127.0.0.53`, `[::1]`, `%lo` = only from the Dell itself. |
| `Peer Address:Port` | `*` for listeners. The other end for connections. |
| `Process` | Program name and PID |

What I expect on the Dell: SSH on `0.0.0.0:22` and `[::]:22` (process `systemd`, because of socket activation), the DNS resolver on `127.0.0.53:53` and `127.0.0.54:53` (TCP and UDP), chrony on `127.0.0.1:323` (UDP), probably networkd's DHCP client on UDP port 68. Everything except port 22 is localhost-only. That's the server's whole attack surface from the network: one port.

A listener of my own, reached from the Acer:

Dell, SSH window 1:

```bash
nc -l 5000                     # listen on TCP port 5000 (if missing: sudo apt install netcat-openbsd)
```

Dell, SSH window 2 (`ssh dell` in a second Git Bash window):

```bash
sudo ss -tlnp | grep 5000      # LISTEN 0.0.0.0:5000 ... "nc"
nc localhost 5000              # type a line + Enter: it appears in window 1. Ctrl + C to end.
```

Acer, Git Bash (start `nc -l 5000` again in window 1 first, it exits after each connection):

```bash
powershell -NoProfile -Command "Test-NetConnection 192.168.1.8 -Port 5000"     # TcpTestSucceeded : True
```

- `nc` (netcat): opens a raw TCP (or UDP with `-u`) connection. Whatever is typed is sent as-is.
- The Acer could connect because nothing blocks port 5000: `ufw status` is `inactive`. Any program that listens on `0.0.0.0` is open to the whole Wi-Fi. Lesson 5's firewall changes that.
- Port closed (nc not running): `TcpTestSucceeded : False`, and on the Dell the kernel answers "connection refused".

#### Part 4: Private vs public, IPv4 vs IPv6

```bash
curl -4 -s https://ifconfig.me ; echo     # my public IPv4, as the internet sees it
curl -6 -s https://ifconfig.me ; echo     # my public IPv6
ip -6 addr show wlp3s0 scope global       # the Dell's own IPv6 address
```

- `ifconfig.me` is a third-party website that replies with the address my request came from. `-4` / `-6` = force IPv4 / IPv6. `; echo` adds the missing newline.
- IPv4: the Dell is `192.168.1.8` inside, but the internet sees the router's public address (NAT). Every device at home shares it.
- IPv6: no NAT. `curl -6` should print the same `2401:...` address the Dell has itself. Every device has its own public IPv6, and only the router's IPv6 firewall stands between it and the internet. One more reason for Lesson 5.
- CGNAT check: the router's status page shows its WAN (internet-side) IPv4. Same as `curl -4` = a real public IPv4, port forwarding can work later. In `100.64.x.x`–`100.127.x.x` (or another private range) = CGNAT or double NAT: inbound IPv4 from the internet is impossible, and remote access needs something like Tailscale or a tunnel (Phase 5).
- Public addresses go in my notes as `<public IPv4>`, never the real value.

#### Part 5: The path

```bash
ip route get 8.8.8.8          # which route and source address the kernel would use
ip neigh                      # Linux's ARP table: LAN neighbours, their MACs, state
tracepath -n 8.8.8.8          # every hop to Google's DNS (-n = no name lookups)
```

- `ip route get 8.8.8.8` → `8.8.8.8 via 192.168.1.1 dev wlp3s0 src 192.168.1.8`: out via the router, over Wi-Fi, from my address.
- `ip neigh` states: `REACHABLE` (confirmed recently), `STALE` (known, not checked lately), `FAILED` (no answer).
- How tracing works: packets are sent with TTL 1, 2, 3... Each router that drops a packet at TTL 0 sends back an ICMP "time exceeded", revealing itself. Hop 1 = my router. A hop 2 in `100.64.x.x`–`100.127.x.x` is a CGNAT hint.
- `no reply` lines = routers that don't answer tracing. Normal.
- `traceroute` (`sudo apt install traceroute`) is the classic tool. Windows has `tracert -d 8.8.8.8` (works from Git Bash).

#### Part 6: HTTP from the terminal

```bash
curl -I https://google.com        # headers only: HTTP/2 301, location: https://www.google.com/
curl -IL https://google.com       # -L = follow redirects to the final answer
curl -sv -o /dev/null https://google.com 2>&1 | grep -E "Established connection|Connected to|SSL connection|subject:|issuer:|< HTTP"
curl -s -o /dev/null -w "dns %{time_namelookup}s  connect %{time_connect}s  tls %{time_appconnect}s  first byte %{time_starttransfer}s  total %{time_total}s\n" https://google.com
```

- `-I` = a HEAD request (headers, no body). `-v` = verbose: the connection, TLS and headers. `-o /dev/null` = throw the body away. `-s` = no progress bar.
- `-v` lines: `Connected to google.com (<ip>) port 443` (TCP), `SSL connection using TLSv1.3` (encryption agreed), `subject:` / `issuer:` (who the certificate belongs to, and who vouches for it), `< HTTP/2 301` (the answer).
- `-w` timings, each one cumulative: DNS lookup → TCP connected → TLS done → total. The same phases happen for every request my API will ever serve.
- Status codes: `2xx` success, `3xx` redirect, `4xx` client error (`404` not found, `401` not logged in), `5xx` server error.

#### My round 1 results (Dec 12)

What Parts 1–3 were for, in one picture (see doubt #23):

```text
The Dell = a building at 192.168.1.8
Ports    = numbered doors
A listening program = someone waiting behind a door
ss -tulpn = walk the corridor, note every door with someone behind it
0.0.0.0 / [::]        = the door opens onto the street (the Wi-Fi)
127.0.0.1 / 127.0.0.53 = an inside door, only reachable from inside the building
nc -l 5000           = I stood behind door 5000 myself
nc localhost 5000    = knocking from inside the building
the Acer test        = knocking from the street
```

Part 1, the ladder: all four steps worked.

| Step | Result | Notes |
|---|---|---|
| `ping 192.168.1.1` | 3/3, 31 / 3 / 6 ms | First reply slower: Wi-Fi waking up from power saving, plus the ARP lookup |
| `ping 8.8.8.8` | 3/3, 18–72 ms, `ttl=118` | The internet works. `118` = ~10 routers away if Google starts at 128. |
| `ping google.com` | 3/3 over IPv6 (`2404:6800:...`), `ttl=116` | DNS works. Linux prefers IPv6 when the network has it. The reply name `tzdelb-...1e100.net`: `1e100.net` is Google's server domain, `del` probably Delhi. |
| `curl -I https://google.com` | `HTTP/2 301`, `location: https://www.google.com/` | A redirect to the `www` name. `alt-svc: h3=":443"` = Google also offers HTTP/3, which runs over UDP. |

Part 2, DNS:

```text
/etc/resolv.conf     nameserver 127.0.0.53     <- programs ask the local resolver
resolvectl status    DNS Servers: 192.168.1.1 fe80::...   <- the resolver asks the router (IPv4 and IPv6)
dig #1  17:51:36   TTL 280   Query time 9 msec   SERVER 127.0.0.53 (UDP)
dig #2  17:51:44   TTL 271   Query time 0 msec   SERVER 127.0.0.53 (UDP)
dig #3  17:52:03   TTL 252   Query time 0 msec   SERVER 127.0.0.53 (TCP)
```

- The TTL fell by exactly the seconds that passed (8 s: 280 → 271, 27 s: 280 → 252). That's a cached answer ageing. When it reaches 0, the resolver asks again.
- `0 msec` = answered from the Dell's own memory, no network at all. `9 msec` = it went at least as far as the router.
- Google's TTL is 300. `280` on the first `dig` = something (the earlier `ping`) had already looked it up 20 s before.
- `+tcp` only changed the hop between `dig` and the local resolver. The answer still came from the cache.
- `getent hosts google.com` gave 4 IPv6 addresses, different from the one `ping` used: Google hands out many addresses to spread the load.
- `DNSSEC=no/unsupported`: no cryptographic check of DNS answers on this network. Normal at home.

Part 3, `sudo ss -tulpn`:

| Proto | Local address:port | Program | Reachable from |
|---|---|---|---|
| tcp + udp | `127.0.0.53%lo:53`, `127.0.0.54:53` | `systemd-resolve` (the DNS resolver) | The Dell only |
| udp | `127.0.0.1:323`, `[::1]:323` | `chronyd` (clock sync's control port) | The Dell only |
| udp | `192.168.1.8%wlp3s0:68` | `systemd-network` (DHCP client, IPv4) | Only the router's DHCP replies (server port 67) |
| udp | `[fe80::...]%wlp3s0:546` | `systemd-network` (DHCPv6 client) | Only the router's DHCPv6 replies (server port 547) |
| tcp | `0.0.0.0:22`, `[::]:22` | `sshd` + `systemd` | The whole network |

- Only port 22 faces the network. That's the Dell's whole attack surface.
- `sshd` and `systemd` both on port 22: systemd opened the socket at boot (socket activation). When the first connection came in, it started `ssh.service` and handed sshd a copy of the open socket, so now both hold it.
- `%lo`, `%wlp3s0` = bound to that one interface only.
- `Send-Q` on a `LISTEN` line = the backlog: how many not-yet-accepted connections may queue. `4096` for sshd, `1` for `nc`.

The `nc` experiment:

```text
window 1:  nc -l 5000                        <- waiting behind door 5000
window 2:  sudo ss -tlnp | grep 5000         LISTEN 0.0.0.0:5000 ... ("nc",pid=2335)
window 2:  nc localhost 5000  -> typed "hello world", "machine"   -> appeared in window 1
window 2:  nc localhost 5000  -> returned at once, nothing printed  <- nobody behind the door anymore
curl -v telnet://192.168.1.8:5000  (on the Dell)  -> Connection refused (no nc running), later Established
```

- `nc -l` serves one connection, then exits. Restart it before each test.
- `nc` to a closed port exits silently (exit code 1). `nc -v` or `curl -v telnet://` says it out loud: `Connection refused` = the machine answered, but nobody listens on that port. Compare `Connection timed out` = no answer at all (machine off, or a firewall silently dropping).
- Connecting to `192.168.1.8` from the Dell itself never leaves the Dell (the kernel delivers it internally), so it doesn't prove the network can reach it.
- Still to do: the knock from the street. Dell: `nc -l 5000`. Acer, Git Bash (its `curl` has `telnet`): `curl -v telnet://192.168.1.8:5000`, type a line, Enter: it appears on the Dell. A tiny two-machine chat. `Ctrl + C` ends it.

Job control (I pressed `Ctrl + Z` on `curl` by accident):

| Key / command | What it does |
|---|---|
| `Ctrl + C` | Stop (end) the running program |
| `Ctrl + Z` | Pause it and get the prompt back: `[1]+ Stopped curl ...`. It still exists, frozen. |
| `jobs` | List paused and background programs, numbered `[1]`, `[2]`... |
| `fg` / `fg %1` | Bring it back to the front (then `Ctrl + C` to end it) |
| `bg %1` | Let it keep running in the background |
| `kill %1` | End job 1 |
| `command &` | Start a program in the background directly |

Logging out with paused jobs: bash says `There are stopped jobs.` once. A second `exit` ends them.

- Jobs belong to one shell. A new login (or the terminal restarting: Kiro printed `History restored`) = a new shell, so `jobs` is empty there. The paused `curl` ended with its old SSH session.

Round 1, second try (Dec 12, 18:33):

```text
Dell:  curl -v telnet://192.168.1.8:5000   -> Connection refused, after 0 ms     (nc not running)
Dell:  nc -l 5000   -> lines appeared, then Ctrl + C
       (exit)
Acer:  curl -v telnet://192.168.1.8:5000
       * connect to 192.168.1.8 port 5000 from 0.0.0.0 port 51982 failed: Connection refused
       * Failed to connect to 192.168.1.8:5000 after 2518 ms
```

- The knock from the street reached the Dell, and the Dell's kernel answered "nobody behind this door" (a TCP reset). That's proof nothing guards the entrance yet: a firewall that drops packets would give `Connection timed out` instead.
- 2518 ms on the Acer vs 0 ms on the Dell: Windows retries a refused connection a couple of times before reporting it. Linux reports it at once.
- `from 0.0.0.0 port 51982`: the connection never got far enough to settle on a local address, so curl shows the wildcard.
- Lines typed in the `nc -l` window always show up there, because the terminal echoes my own keys. They only prove a connection if they were typed on the other end.
- Still missing: the successful knock. It needs both at once: `nc -l 5000` running in one window (`ssh dell`) while the Acer's `curl` runs in a second Git Bash window. In the first try I closed nc before running curl.

Side note: updates went from 40 to 6 (the login banner on Dec 12, 18:33), and the banner now says `*** System restart required ***`. Usually a new kernel. Which packages: `cat /var/run/reboot-required.pkgs`. The remaining 6: `apt list --upgradable`. They're often "phased" updates, which Ubuntu rolls out to machines gradually on purpose.
- Why bother, when the old private key is gone? Every line in `authorized_keys` is a way in. A copy of the old key could exist somewhere (a backup, another folder). Keep only keys that are in use.

### `Saving key "$env:ACER\\.ssh\\id_ed25519_dell" failed: No such file or directory`

- Typed in Command Prompt (`C:\Users\ACER>`): `ssh-keygen -t ed25519 -f $env:ACER\.ssh\id_ed25519_dell -C "acer-to-dell"`.
- Cause 1: `$env:...` is PowerShell syntax. cmd doesn't know it, so it passed the text `$env:ACER\.ssh\...` to ssh-keygen unchanged. ssh-keygen treated it as a folder called `$env:ACER` inside `C:\Users\ACER`, which doesn't exist.
- Cause 2: `USERPROFILE` had been replaced with `ACER`. `USERPROFILE` is the variable's real name. There's no variable called `ACER`, even in PowerShell.
- Nothing was saved or overwritten. The Dell key from Dec 3 was already there.
- Fix: use the right shell's syntax (table in Lesson 2, Step 1), or the full path `C:\Users\ACER\.ssh\...`, which works everywhere.
- Lesson: check the prompt before pasting. `PS` in front = PowerShell.

Same mistake in PowerShell: `scp $env:ACER\.ssh\id_ed25519_dell.pub ...` (from `E:\study material\Linux`) gave `scp.exe: stat local "/.ssh/id_ed25519_dell.pub": No such file or directory`.
- An environment variable that doesn't exist is silently empty. No error. `$env:ACER\.ssh\...` became `\.ssh\...`.
- A path starting with `\` means "the root of the current drive". I was on `E:`, so scp looked for `E:\.ssh\id_ed25519_dell.pub`.
- `stat local` = scp couldn't look up the local (Acer-side) file.which Ubuntu rolls out to machines gradually on purpose.

#### My round 2 results (Dec 12)

Part 4, public vs private (real addresses replaced with placeholders: this repo is public):

| Where | What it showed | Meaning |
|---|---|---|
| Router status page, WAN | Encapsulation `PPPoE`, IP `100.6.x.x`, mask `255.255.255.255`, gateway `10.240.x.x`, Airtel DNS servers, own IPv6 | The router's address on the ISP's side |
| `curl -4 ifconfig.me` | `223.x.x.x` | What the internet sees |
| `curl -6 ifconfig.me` | The Dell's own `2401:...:66e3` | IPv6: no NAT at all |

- Router WAN ≠ what the internet sees = CGNAT. Airtel puts my router inside its own private network and translates again before the internet. Confirmed by the gateway `10.240.x.x` (a private address) and by `tracepath` hop 2.
- `100.6.x.x` isn't in the official shared range (`100.64`–`100.127`). ISPs sometimes use other unannounced space internally. The decisive test is the comparison, not the range.
- Consequences:
  - Nobody on the internet can open an IPv4 connection to the Dell. Router port forwarding can't change that. Good for safety, a blocker for hosting.
  - IPv6 is different: the Dell has its own public address. Whether the internet can reach it depends only on the router's IPv6 firewall, which I haven't tested. The Dell's own firewall (Lesson 5) protects it either way.
  - Remote access from outside (office): Tailscale, which only makes outgoing connections (doubt #17). Public websites later (Phase 5): a tunnel such as Cloudflare Tunnel, IPv6 only, or a paid static IPv4 from Airtel.
- PPPoE (Point-to-Point Protocol over Ethernet): the router logs in to Airtel with a username and password, like dial-up did. The PPP username is my Airtel account ID: private, never in notes or screenshots.
- Mask `255.255.255.255` = a point-to-point link: just the router and Airtel's gateway, no neighbours.
- My IPv6 address ends in `xxxx:xxff:fexx:xxxx` (real value kept out of the repo). The `ff:fe` in the middle gives it away: it's EUI-64, built from the Wi-Fi MAC (the MAC split in half, `ff:fe` inserted, one bit flipped). So every website the Dell talks to over IPv6 can see its MAC. The Acer shows a "Temporary IPv6 Address" because Windows uses privacy extensions: extra random addresses for outgoing traffic. The Linux equivalent in netplan: `ipv6-privacy: true` under the interface. Optional.

Part 5, the path:

```text
ip route get 8.8.8.8  ->  8.8.8.8 via 192.168.1.1 dev wlp3s0 src 192.168.1.8 uid 1000 cache
ip neigh
192.168.1.1                 dev wlp3s0 lladdr <router MAC>  STALE
192.168.1.12                dev wlp3s0 lladdr <Acer MAC>    REACHABLE
fe80::<router>              dev wlp3s0 lladdr <router MAC>  router STALE
tracepath -n 8.8.8.8
 1?: [LOCALHOST]                pmtu 1500
 1:  192.168.1.1                 6.3 ms
 2:  192.168.1.1                 3.1 ms  pmtu 1480
 2:  10.240.x.x                 10.1 ms
 3:  no reply
 4:  125.16.191.65             126.9 ms  asymm 3
 5:  116.119.52.34              14.0 ms  asymm 4
 6:  72.14.243.0                16.0 ms  asymm 5
 7:  send failed
     Resume: pmtu 1480
```

| Hop | Who | Notes |
|---|---|---|
| 1 | My router | |
| 2 (twice) | Router again, then Airtel's gateway (`10.240.x.x`, private) | The router's second line = "this packet is too big for the next link". tracepath retried with 1480 bytes. |
| 3 | No reply | Probably Airtel's CGNAT box. Many routers don't answer these probes. |
| 4–5 | Airtel's public backbone | `126 ms` at hop 4 but `14 ms` at hop 5: routers treat replying to probes as low priority. A single slow hop doesn't mean slow traffic, only a slow answer. |
| 6 | `72.14.x.x` = Google's network | Entered Google ~16 ms from home |
| 7 | `send failed` | The trace stopped before 8.8.8.8 itself. Google's internal routers usually stay silent. The path works: `ping 8.8.8.8` replied in round 1. |

- MTU = the biggest packet a link carries. 1500 on Wi-Fi and Ethernet, 1480 past my router: PPPoE and Airtel's setup add their own header to each packet, leaving less room. Linux found that out by itself (path MTU discovery) and remembers it per destination.
- `asymm 3`: the reply came back over a different number of hops than the probe went out. Internet paths often differ in each direction.
- `ip route get ... uid 1000 cache`: routes can depend on the user, and `cache` = the answer is also stored in the kernel's route cache.
- `ip neigh`: the router's IPv4 and IPv6 entries share one MAC (same box). The Acer is `REACHABLE` because we talked moments ago, the router `STALE` (known, not re-checked lately).

Part 6, HTTPS:

```text
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768 / id-ecPublicKey
*   subject: CN=*.google.com
*   issuer: C=US; O=Google Trust Services; CN=WE2
< HTTP/2 301
dns 0.000967s  connect 0.013610s  tls 0.032456s  total 0.115209s
```

| Part | Meaning |
|---|---|
| `TLSv1.3` | The newest version of TLS, the encryption under HTTPS |
| `TLS_AES_256_GCM_SHA384` | The cipher suite: AES-256 in GCM mode encrypts the data, SHA-384 helps derive the keys |
| `X25519MLKEM768` | Key exchange: classic X25519 combined with ML-KEM-768, a post-quantum algorithm (NIST standard FIPS 203). Protects today's traffic against someone recording it now and decrypting it with a quantum computer later. |
| `id-ecPublicKey` | The certificate's key is an elliptic-curve key |
| `subject: CN=*.google.com` | Who the certificate belongs to. `*` = a wildcard: any name one level under google.com. |
| `issuer: ... Google Trust Services; CN=WE2` | Who vouches for it: Google's own certificate authority (CA), intermediate "WE2". The Dell trusts it because the chain ends at a root CA in `/etc/ssl/certs` (package `ca-certificates`). In Phase 5 my own sites get certificates from Let's Encrypt the same way. |

Timings (cumulative, each counted from the start):

| Stage | Done at | Took |
|---|---|---|
| DNS | 1 ms | 1 ms: cached |
| TCP connected | 13.6 ms | ~12.6 ms: one round trip (SYN, SYN-ACK) |
| TLS done | 32.5 ms | ~19 ms: TLS 1.3 needs one round trip plus the crypto |
| Total | 115 ms | ~83 ms more: Google preparing and sending the answer |

- Add `%{time_starttransfer}` to see when the first byte of the answer arrived (TTFB, time to first byte). For my own API later, a big gap between TLS and first byte = my code is slow, not the network.
- No `Connected to` line: newer curl prints `Established connection to ...` instead (same as in the `nc` test). Grep for both.
- Check a variable before using it: `echo $env:ACER` prints nothing, `echo $env:USERPROFILE` prints `C:\Users\ACER`. Linux is the same: `echo $NOPE` prints an empty line.
- Fix: the full path, `scp C:\Users\ACER\.ssh\id_ed25519_dell.pub atrocity@192.168.1.11:acer-to-dell.pub`.
- `>>` on the next line = PowerShell thought the command wasn't finished (often an invisible extra character from copy-paste). `Enter` runs it, `Ctrl + C` cancels it.

### `'C:\Users\ACER\.ssh' is not recognized as an internal or external command`

- Typed `C:\Users\ACER\.ssh` on its own, in an admin cmd window (`C:\Windows\System32>`).
- Cause: a path is a place, not a command. cmd tried to run it as a program.
- Fix: `cd C:\Users\ACER\.ssh` to go there, `dir` to list it. For Lesson 2 there's no need to go there at all: the commands use the full path.
- Linux does the same: typing `/etc` gives `bash: /etc: Is a directory`.

### `Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)`

- Cause: ran `apt install ...` without `sudo`. Installing and removing changes system files, so only root can.
- The lock file: apt and dpkg lock `/var/lib/dpkg/lock-frontend` while they work, so two package operations can never run at once and corrupt the database. `13: Permission denied` = I wasn't allowed to even open the lock.
- Fix: put `sudo` in front.
- Related, later: `Could not get lock ... It is held by process 1234 (unattended-upgr)` = another apt is already running, often the automatic security updates. Wait a few minutes and try again. Never delete the lock file.

### `Unable to locate package purge`

- Typed: `sudo apt install sudo apt purge --autoremove modemmanager`. Two commands glued together.
- Cause: everything after `apt install` is read as package names: `sudo`, `apt`, `purge`, `modemmanager`. There's no package called `purge`.
- Lucky part: apt checks every name before doing anything, so nothing happened. If all the names had existed, it would have tried to install them.
- Fix: one command per line, exactly as written: `sudo apt purge --autoremove modemmanager`.

### `E: Unable to locate package modemanger`

- Cause: typo. The package is `modemmanager` (modem + manager). "Unable to locate" = no package by that name exists in apt's lists.
- Also common: using the service name (`ModemManager`) instead of the package name. Package names are lowercase.
- Fix: find the real name with `dpkg -S /usr/sbin/ModemManager` or `apt list --installed 2>/dev/null | grep -i modem`, or type the start and press `Tab`.
- For packages that aren't installed yet: `apt search <word>`. If a package that should exist isn't found, run `sudo apt update` first.

### `cut: invalid usage: expects one of -fields (-f), -chars (-c) or -bytes (-b)`

- Typed: `cut -d: f1,3,4 /etc/passwd`.
- Cause: `f1,3,4` without the `-` isn't an option. `cut` treated it as a file name and found no `-f`, `-c` or `-b`.
- Fix: `cut -d: -f1,3,7 /etc/passwd`.
- Lesson: same as `df -ht`. Options start with `-`, and every letter counts.
- Same family: `journalctl ----since` (4 dashes) gave `unrecognized option '----since'`.
- The rule: short options = one dash + one letter (`-f`, `-n 10`, and they can be combined: `-hT`). Long options = two dashes + a word (`--since`, `--no-pager`).

### `df -ht`: "option requires an argument -- 't'"

- Cause: options are case-sensitive. Lowercase `-t` means "only show this filesystem type" and needs a value after it. Capital `-T` adds the Type column.
- Fix: `df -hT`, or `df -h -t ext4` to filter.
- Lesson: when an option misbehaves, run `command --help` and check the exact letter and case.

### Boot takes ~1 minute to reach `login:`

Status: solved. Diagnosed with `systemd-analyze`, `systemd-analyze blame` and `systemd-analyze critical-chain` (see "Boot time" in Phase 1 and doubt #2).

- Clue: `ip addr` shows Ethernet `enp2s0` with `NO-CARRIER` (no cable).
- Confirmed: `systemd-analyze blame | head -n 5` shows `systemd-networkd-wait-online.service` at the top.
- Cause: netplan has `enp2s0` configured, so boot waits for a network that will never come up until the wait times out.
- Fix: add `optional: true` under `enp2s0` in `/etc/netplan/00-installer-config.yaml`, then `sudo netplan try`. Full steps in "Fix: boot delay from the unplugged Ethernet port" (Phase 2).
- Why exactly ~2 minutes: `systemd-networkd-wait-online` gives up after 120 seconds by default. A delay that matches a round timeout is a strong clue that something is waiting, not working.
- Result: boot ~2 min → ~4 s. My netplan file turned out to be `/etc/netplan/00-installer-config.yaml` (found with `sudo grep -l enp2s0 /etc/netplan/*.yaml`), not `50-cloud-init.yaml`.
- Lesson: measure first (`systemd-analyze blame`), back up before editing (`cp file file.bak`), apply network changes with `netplan try` so a mistake rolls itself back.

### `systemd-networkd-wait-online: Timeout occurred while waiting for network connectivity` after boot

- Seen: in `journalctl -b -p err` for the boot of Nov 23. Boot at 20:09:50, timeout at 20:46:36.
- What it means: `systemd-networkd-wait-online` waits until every required interface is "online", then exits. It gives up after 120 s. So at 20:44:36 something started it, and 2 minutes later at least one required interface still wasn't online.
- Not the boot delay coming back: if it had run during boot, the timeout would be at ~20:11:50.
- Who started it: `apt-daily-upgrade.service` (Ubuntu's daily automatic-update job, started by a timer). Its helper `apt-helper` ran the wait-online program directly as a child process, not as the `systemd-networkd-wait-online.service` unit:

```text
20:46:05 systemd[1]: Starting apt-daily-upgrade.service - Daily apt upgrade and clean activities...
20:46:36 systemd-networkd-wait-online[1972]: Timeout occurred while waiting for network connectivity.
20:46:36 apt-helper[1970]: E: Sub-process /lib/systemd/systemd-networkd-wait-online returned an error code (1)
20:46:55 systemd[1]: Finished apt-daily-upgrade.service - Daily apt upgrade and clean activities.
20:46:55 systemd[1]: apt-daily-upgrade.service: Consumed 15.431s CPU time over 49.819s wall clock time, 424.2M memory peak.
```

  - PIDs back this up: `apt-helper` is 1970 and wait-online is 1972. Numbers that close mean apt-helper started it a moment earlier.
  - It waited ~30 s (20:46:05 → 20:46:36), apt-helper's own limit, not the unit's 120 s.
  - Harmless: the upgrade job finished anyway ("Finished ..."). Its unit runs the wait as `ExecStartPre=-...`, and the `-` means "ignore if this fails".
  - Why `journalctl -u systemd-networkd-wait-online` can't show this: `-u` filters by unit, and this run belonged to `apt-daily-upgrade.service`. Look there: `journalctl -b -u apt-daily-upgrade`.
  - Side lesson: systemd measures every service. `424.2M memory peak` = the daily upgrade briefly needed ~0.4 GB of RAM.
- `networkctl` at the time of checking:

```text
IDX LINK    TYPE     OPERATIONAL SETUP
  1 lo      loopback carrier     unmanaged
  2 enp2s0  ether    no-carrier  configuring
  3 wlp3s0  wlan     routable    configured
```

  - Wi-Fi was fine: `routable` + `configured`. No Wi-Fi drop in the log window either.
  - `enp2s0` is stuck at `configuring`: networkd manages it, but with no cable it can never finish.
- Likely cause: two different ways of asking "is the network online?"
  1. At boot, the `systemd-networkd-wait-online.service` unit runs with a netplan drop-in that names only the non-optional interfaces (`-i wlp3s0`). So `optional: true` works there, and boot is fast.
  2. `apt-helper` runs the bare program without those options. Then it waits for every interface networkd manages, including `enp2s0`, which will never be ready. It times out every time.
  - Background: netplan switched to that per-interface drop-in instead of marking links `RequiredForOnline` ([netplan PR #456](https://github.com/canonical/netplan/pull/456)). The same apt-helper timeout shows up wherever networkd has a link that never comes up ([example](https://blinkinglightsclub.hashnode.dev/proxmox-lxc-apt-wait-online-timeout)).
- Diagnose (confirm the theory):

```bash
networkctl                                                   # every link and its state
journalctl -b -u systemd-networkd-wait-online --no-pager     # the boot-time run (note: networkd, with a d)
journalctl -b --since "20:44" --until "20:47" --no-pager     # what else happened then
systemctl list-dependencies --reverse network-online.target  # who wants "network online"
systemctl cat systemd-networkd-wait-online                   # the unit + netplan's drop-in: look for "-i wlp3s0"
networkctl status enp2s0 | grep -i required                  # "Required For Online: yes" = counted by the bare wait
sudo /lib/systemd/systemd-networkd-wait-online --timeout=15; echo "exit code: $?"          # bare, like apt-helper: expect 1 after 15 s
sudo /lib/systemd/systemd-networkd-wait-online -i wlp3s0 --timeout=15; echo "exit code: $?" # Wi-Fi only: expect 0 at once
```

- `command not found` on the wait-online line: the path or name was mistyped (`systemd-network-wait-online` is missing the `d`). Copy the exact path from the log (`/lib/systemd/systemd-networkd-wait-online`), or type `/lib/systemd/systemd-netw` and press `Tab`. Check the file exists: `ls -l /lib/systemd/ | grep wait-online`.
- `/lib` and `/usr/lib` are the same folder on modern Ubuntu (`/lib` is a symlink to `usr/lib`, check with `ls -ld /lib`).

  - `networkctl` columns: `OPERATIONAL` = link state (`routable` = has an IP and a route to the internet, `no-carrier` = no cable/signal, `off`). `SETUP` = networkd's progress (`configured` = done, `configuring` = still working, `unmanaged` = not networkd's job, `failed`).
  - Run the wait by hand with a short timeout: `exit code: 0` = online right now, non-zero = it would time out again.
  - `$?` = the exit code of the last command. `0` means success, anything else means failure.
  - `;` = run the next command no matter what. `&&` would only run it if the first one succeeded.
- Fix options (once the theory is confirmed):

| Option | How | Trade-off |
|---|---|---|
| A. Ignore | Nothing | Harmless: ~30 s of waiting and one error line per apt run. |
| B. Remove `enp2s0` from netplan (my pick) | Delete the `enp2s0:` block (keep the backup), `sudo netplan try`. networkd then shows it as `unmanaged`, and every wait ignores unmanaged links. | The block does nothing useful today (it has no `dhcp4`). When I want Ethernet, add it back with `dhcp4: true`. |
| C. Use Ethernet | Plug in a cable and add `dhcp4: true` | Best for a server long-term: steadier than this Wi-Fi card. Needs a cable run to the router. |

- Confirmed (Nov 23):

| Test | Result | Meaning |
|---|---|---|
| `systemctl cat systemd-networkd-wait-online` | Main unit runs the bare `ExecStart=/usr/lib/systemd/systemd-networkd-wait-online`. Netplan adds a drop-in, `/run/systemd/generator.late/systemd-networkd-wait-online.service.d/10-netplan.conf`. | Boot uses netplan's version, everything else gets the bare program. |
| `networkctl status enp2s0 \| grep -i required` | `yes` | The bare wait counts Ethernet as required. |
| Bare wait, `--timeout=15` | Timeout, `exit code: 1` | Same failure apt-helper hits. |
| `-i wlp3s0 --timeout=15` | `exit code: 0` at once | Wi-Fi alone is online. Only Ethernet blocks the bare wait. |

- Cause: `enp2s0` is managed by networkd (it's in netplan), has no cable, and counts as required for online. `optional: true` only reaches the boot-time unit through netplan's drop-in. `apt-helper` runs the bare program, which waits for Ethernet and times out.
- Fix chosen: B, remove the `enp2s0` block from netplan.

#### Fix steps

```bash
sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.bak2
sudo nano /etc/netplan/00-installer-config.yaml
```

- `.bak2`: a second backup. `.bak` already holds the original from before `optional: true`.
- In nano, put the cursor on `  ethernets:` and press `Ctrl + K` six times. That cuts the whole Ethernet section: `ethernets:`, `enp2s0:`, `match:`, `macaddress:`, `set-name:`, `optional:`.
- Delete `ethernets:` too. An empty `ethernets:` with nothing under it isn't valid for netplan.

The file afterwards (Wi-Fi name and password hidden):

```yaml
# This is the network config written by 'subiquity'
network:
  version: 2
  wifis:
    wlp3s0:
      access-points:
        <wifi-name>:
          password: <hidden>
      dhcp4: true
```

Apply and check:

```bash
sudo netplan generate                     # no output = valid
sudo netplan try                          # Enter to keep. Wi-Fi is unchanged, so the connection stays up.
networkctl                                # enp2s0 SETUP should now be "unmanaged"
sudo /lib/systemd/systemd-networkd-wait-online --timeout=15; echo "exit code: $?"   # now 0 at once
sudo systemctl start apt-daily.service    # run the daily "apt update" job now. Takes a few seconds.
journalctl -u apt-daily -n 10 --no-pager  # no "Timeout occurred" / "returned an error code (1)"
```

- `systemctl start apt-daily.service` is a real test of the fix: this job runs the same `apt-helper wait-online` before refreshing the package lists. Harmless, it only runs `apt update`.
- If `networkctl` still shows `configuring` for `enp2s0`, run `sudo networkctl reload` or reboot.
- The name `enp2s0` stays the same without `set-name`. It's the name Linux picks by default for that slot (`p2s0` = PCI bus 2, slot 0).

Undo: `sudo cp /etc/netplan/00-installer-config.yaml.bak2 /etc/netplan/00-installer-config.yaml`, then `sudo netplan apply`.

- Attempt 1 (Nov 23, 22:27): `netplan try` said `Configuration accepted`, but `networkctl` still showed `enp2s0 ... configuring`. The bare wait still timed out (`exit code: 1`), and the `apt-daily` test still failed after ~31 s (22:27:24 → 22:27:55).
- Lesson: `Configuration accepted` only means netplan applied a valid file. It doesn't prove the change did what I wanted. Check the effect, not the command's message.
- Find out where it's stuck, from config file to running system:

```bash
sudo grep -v password /etc/netplan/00-installer-config.yaml   # 0. the file itself, password hidden: no "ethernets:" expected
sudo netplan get ethernets                              # 1. what netplan reads: "null" = Ethernet block is gone
ls -l /run/systemd/network/                             # 2. what netplan generated: no 10-netplan-enp2s0.* files expected
networkctl status enp2s0 | grep -i "network file"       # 3. what networkd is using right now for enp2s0
```

- Re-test after attempt 1 (same evening): still `configuring`, still `exit code: 1`. Re-running the same tests doesn't change anything. The checks above show which layer the change got stuck in.

  - `netplan get <key>`: print one part of the merged netplan config. Asking only for `ethernets` keeps the Wi-Fi password off the screen. (Plain `sudo netplan get` prints everything, including the password.)
  - `/run/systemd/network/`: netplan turns the YAML into networkd files here (`.network` = IP settings, `.link` = naming). It lives in RAM and is rebuilt on every `netplan apply` and every boot.
  - `Network File:` = the file networkd matched to this link. `n/a` = unmanaged.

| 1. `netplan get ethernets` | 2. enp2s0 files in `/run/systemd/network/` | Meaning | Next step |
|---|---|---|---|
| Still shows `enp2s0` | (any) | The edit didn't save, or was in the wrong place | Redo the nano edit and check with `sudo grep -v password /etc/netplan/00-installer-config.yaml` |
| `null` | Still there | Netplan didn't regenerate | `sudo netplan apply` |
| `null` | Gone, but `Network File:` still points to one | networkd hasn't let go of the link yet | `sudo networkctl reload`, then `networkctl`. Still `configuring`: `sudo reboot` |

- Check results:

| # | Result | Meaning |
|---|---|---|
| 0 | No `ethernets:` in the file | Edit saved |
| 1 | `null` | Netplan no longer configures Ethernet |
| 2 | Only `10-netplan-wlp3s0.network`, plus `zzzz-dracut-default.network` | Netplan's Ethernet files are gone, but there's a second file I didn't know about |
| 3 | `Network File: /run/systemd/network/zzzz-dracut-default.network` | networkd now manages `enp2s0` with that file |

- Real cause: a catch-all network file from dracut, not netplan.
  - dracut builds the initramfs: the small temporary system that boots first, finds the disk (LVM here), and hands over to the real system. Ubuntu switched to dracut in 25.10.
  - On Ubuntu 26.04 Server, dracut's network module (`dyn-netconf`, pulled in by the `ubuntu-server` package) writes `/run/systemd/network/zzzz-dracut-default.network` during early boot: "DHCP on any interface". `/run` carries over into the real system, so networkd keeps using it.
  - How networkd picks a file: it sorts all `.network` files by name and uses the first one whose `[Match]` fits. `10-netplan-...` comes first. `zzzz-...` is named to sort last, so it catches every interface nobody else configured.
  - So removing `enp2s0` from netplan didn't free it. The catch-all simply took over, still "required for online", still no cable.
  - Known Ubuntu 26.04 bug: [Ubuntu Discourse thread](https://discourse.ubuntu.com/t/server-installation-creates-conflicting-dracut-and-netplan-networking-configuration/87238), Launchpad #2163380 (dracut) and #2166411 (subiquity).
- Fix: mask the dracut file (override it from `/etc`):

```bash
cat /run/systemd/network/zzzz-dracut-default.network            # look first: the catch-all [Match] + DHCP
sudo mkdir -p /etc/systemd/network
sudo ln -s /dev/null /etc/systemd/network/zzzz-dracut-default.network
ls -l /etc/systemd/network/                                     # zzzz-dracut-default.network -> /dev/null
sudo networkctl reload
networkctl                                                      # enp2s0: SETUP unmanaged
networkctl status enp2s0 | grep -i "network file"               # n/a
date
sudo /lib/systemd/systemd-networkd-wait-online --timeout=15; echo "exit code: $?"   # 0
sudo systemctl start apt-daily.service
journalctl -u apt-daily -n 5 --no-pager                         # newest lines: no "Timeout occurred"
```

  - Priority for networkd files with the same name: `/etc/systemd/network/` beats `/run/systemd/network/`, which beats `/usr/lib/systemd/network/`. Same idea as unit files: `/etc` = mine, and mine wins.
  - `ln -s <target> <link>`: create a symbolic link (a shortcut). Here the link points at `/dev/null`.
  - A config file that points at `/dev/null` reads as empty, so it's ignored. That's called masking. `systemctl mask` uses the same trick for services.
  - If `networkctl` still shows `configuring` after the reload, run `sudo reboot`. The mask in `/etc` survives reboots, and the `/run` file comes back each boot but gets ignored.
  - Undo: `sudo rm /etc/systemd/network/zzzz-dracut-default.network`, then `sudo networkctl reload`.
  - Side effect: an Ethernet cable plugged in now gets no IP until `enp2s0` is added back to netplan with `dhcp4: true`. Before, the catch-all would have run DHCP on it.
- Bigger fix, not needed now: stop dracut generating the file at all. Add `omit_dracutmodules+=" dyn-netconf "` to a file in `/etc/dracut.conf.d/`, then rebuild the initramfs with `sudo dracut --regenerate-all --force`. That rebuilds the boot image, and a broken initramfs means no boot, so the mask is the safer choice here. Don't `apt purge dracut-network`: it also removes the `ubuntu-server` meta-package.
- Lesson: when a change has no effect, follow it layer by layer (file → generated config → what the service actually uses). The third layer showed a file I didn't know existed.
- Status: solved (Nov 23). `enp2s0` removed from netplan, and `/etc/systemd/network/zzzz-dracut-default.network -> /dev/null` masks dracut's catch-all. `enp2s0` is now unmanaged, so the bare wait-online and `apt-daily` no longer wait for it.

### `touch: cannot touch 'api/server.js': No such file or directory`

- Seen: Assignment 4, Part 1b, running `touch api/server.js`.
- Meaning: `touch` creates files, not folders. There was no `api` folder in the current directory, so the file had nowhere to go.
- Likely causes: not in `~/practice` (`pwd`), the `mkdir -p ~/practice/{api,frontend,scripts}` step skipped or failed, or spaces inside the braces (which creates junk folders named `{api,`, `frontend,`, `scripts}`).
- Fix: `pwd` and `ls ~/practice` to see which one. Then `mkdir -p ~/practice/{api,frontend,scripts}` (no spaces), `cd ~/practice`, and retry. Remove any junk folders with `rmdir`, quoting the names.
- Cause on my Dell: _fill in_
- Lesson: a relative path depends on `pwd`. When a path "doesn't exist", check where I am first.

### `ath10k_pci ... AER: Error of this Agent is reported first` keeps printing

- Seen: this line repeats on the Dell's screen, over and over.
- Meaning: the Wi-Fi card (driver `ath10k_pci`) is reporting errors on its PCIe link. See "Kernel messages: the ath10k AER spam" in Phase 1.
- Likely cause: `Correctable` errors from ASPM power saving. Very common with Qualcomm Atheros cards. Harmless, but floods the log.
- Quick relief: `sudo dmesg -n 3` hides it from the screen until the next reboot.
- Repeats every few seconds to ~30 s (seen at 430 s, 430.8 s, 457 s, 480 s after boot).
- Not caused by the netplan edit: netplan only sets IPs and Wi-Fi login, the edit was on Ethernet, and AER is a hardware link error on the Wi-Fi card.
- `sudo diff` of the backup and the current file: only `7a8 > optional: true`. Nothing else changed.
- `sudo dmesg -n 3` worked: the lines stopped appearing on screen.
- AER lines per boot (`journalctl -k -b -N | grep -c "AER"`):

| Boot | When | Length | AER lines |
|---|---|---|---|
| -5 | Fri 20 Nov | 23 min | 508 |
| -4 | Sat 21 → Sun 22 Nov | ~22 h | 4 |
| -3 | Sun 22 Nov | 4.5 h | 4 |
| -2 | Sun 22 Nov | 2 h | 4 |
| -1 | Sun 22 Nov | 2.5 min | 217 |
| 0 | Sun 22 Nov | 19 min | 2,889 |

- Reading it: 4 is probably the normal startup lines (`AER: enabled with IRQ ...`, one per PCIe port), meaning zero errors. Some boots are clean and some are flooded, so whatever the timing of the edit, the config can't be the trigger. The flood also existed on Friday.
- ASPM policy is `[default]`: Linux keeps whatever ASPM settings the BIOS chose. So the ASPM test (Step 2) is worth running, while the errors are still flowing.
- Boot of Nov 23, 20:09: no AER lines at `err` priority (`journalctl -b -p err` showed only KHO, SGX and a wait-online timeout). Looks like one of the clean boots. Count with `journalctl -k -b | grep -c "AER"` to add it to the table.
- Status: diagnosing. Next: check the severity and ASPM state (Step 1), test ASPM live (Step 2), then add a GRUB boot option (Step 3).

### Typed a passphrase by mistake in `ssh-keygen`

- Seen: Phase 2, Lesson 2, Step 1 (Dec 3). Typed something at `Enter passphrase (empty for no passphrase):` without meaning to.
- Meaning: not an error. The passphrase encrypts the private key file and never leaves the Acer. Step 1 asks for one anyway.
- Check: `ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519_dell`. `ssh-ed25519 AAAA...` = I remember it. `incorrect passphrase supplied to decrypt private key` = I don't.
- Remember it: keep it (Step 4's agent means typing it about once), or change or remove it with `ssh-keygen -p -f $env:USERPROFILE\.ssh\id_ed25519_dell`.
- Forgot it: it can't be recovered. Make the key again (Step 1, `y` to `Overwrite`, because it names `id_ed25519_dell` and the key isn't on the Dell yet). Details in doubt #18.
- Status: solved (Dec 8). Key made again without a passphrase. See "SSH asks for the key passphrase, then for the password anyway".

### `ssh atrocity@192.168.1.11`: Connection timed out

- Seen: SSH from the Acer timed out. `ping 192.168.1.11` → `Request timed out`.
- Checked from the Acer (Kiro): the Acer was on the home Wi-Fi (`192.168.1.4`), so the network was fine. A ping sweep plus `arp -a` found a device with the Dell's MAC prefix (`10-5b-ad-...`) at `192.168.1.8`. It answered ping with `TTL=64` (Linux), and port 22 greeted with `SSH-2.0-OpenSSH_10.2p1 Ubuntu`.
- Cause: DHCP moved the Dell back from `.11` to `.8`. `.11` now belongs to another device on the LAN (a random-looking MAC, probably a phone).
- Fix: `ssh atrocity@192.168.1.8`, and change `HostName` in `~/.ssh/config` to `192.168.1.8` so `ssh dell` works again. Confirm the fingerprint (`SHA256:uKb8...rXWE`) on the first login to the new address.
- Lasting fix: DHCP reservation in the router (Lesson 3).
- Status: _fill in after logging in_

### `[UFW BLOCK]` from `192.168.1.13` to the router (`DST=192.168.1.1`)

- Seen (Dec 23, kernel log, first minutes after a boot), MACs left out:

```text
[   46.108668] [UFW BLOCK] IN=wlp3s0 OUT= MAC=<dell-mac>:<sender-mac>:08:00 SRC=192.168.1.13 DST=192.168.1.1 LEN=514 TOS=0x00 PREC=0x00 TTL=64 ID=53203 DF PROTO=UDP SPT=35093 DPT=50604 LEN=494
```

  The same again at 89 s and 139 s after boot, each time with new random ports. Mixed in with them: the router's IGMP noise (Lesson 5), and one boot message, `input: PS/2 Generic Mouse as /devices/platform/i8042/serio1/input/input6`. That's the kernel finding the touchpad on `i8042`, the laptop's built-in keyboard/touchpad controller. Harmless, every boot.

| Field | Meaning |
|---|---|
| `SRC=192.168.1.13` | Another device on the Wi-Fi. Not the Acer (`.12`), not the Dell (`.8`). |
| `TTL=64` | Not Windows (128): Linux, Android, Apple or an embedded gadget |
| `DST=192.168.1.1` | Meant for the router |
| `MAC=` bytes 1–6 | Who the frame was handed to: the Dell's Wi-Fi card (`10:5b:ad:...`) |
| `MAC=` bytes 7–12 | Who sent it. Prefix `48:5c:2c` = Earda Technologies, a maker of Wi-Fi modules for smart-home products (smart plugs and the like). It's the factory MAC (phones usually use a random one per network), so probably not a phone. |
| `SPT` / `DPT` | Random high ports on both sides |
| `LEN=514` / `LEN=494` | The whole IP packet / its UDP part (8-byte header + 486 bytes of data) |
| `OUT=` (empty) | The Dell didn't pass it on |

- Meaning: on a LAN, frames are delivered by MAC. To reach `192.168.1.1`, device `.13` looks up the router's MAC in its ARP table (what `ip neigh` shows on Linux). It has the Dell's MAC written there, so its packets for the router land on the Dell.
- What the Dell does with them: nothing. It isn't a router (IP forwarding off: `disabled (routed)` in `ufw status verbose`). UFW's built-in `ufw-not-local` chain (`/etc/ufw/before.rules`) drops packets addressed to another machine, and logs them.
- Likely cause: a stale or wrong ARP entry on that device, or a quirk in the router's Wi-Fi. It doesn't fit an attack: ARP spoofing points the router's IP at the attacker's own MAC, to read the traffic. Pointing it at the Dell gains nobody anything.
- Harm: none to the Dell. That device loses some packets meant for the router.
- First seen Dec 23. The Dec 18 firewall test showed only the IGMP noise.
- Don't add a UFW rule for it: the Dell has no use for packets meant for the router.
- Checks:

```bash
journalctl -k -b | grep 'UFW BLOCK' | grep -v 'PROTO=2' | tail -n 5   # this boot's blocks, IGMP noise hidden
sudo iptables -L ufw-not-local -v -n                                   # the chain's rules, with counters
```

  - Router page (`http://192.168.1.1`) → connected devices / DHCP clients: which device is `.13`?
  - `ufw-not-local` rows: three `RETURN`s (packets for the Dell, multicast, broadcast: those go on to the normal rules), the logging row (`limit: avg 3/min burst 10`), then `DROP`. `pkts` on the `DROP` row = packets thrown away since boot.
  - UFW's logging is rate-limited (about 3 lines a minute after a first burst of 10), so the log is a sample. The counters count every packet.
  - Optional: restart that device. That empties its ARP table. If the lines stop, that was it.
- Status: open. To fill in: which device `.13` is, and the `DROP` count.

Sources: [OUI lookup for 48:5C:2C](https://aruljohn.com/mac/485C2C), [Earda FAQ](https://www.eardatek.com/faq.html).

### `sudo reboot` and `sudo poweroff` get stuck

- Seen (Dec 23): both hang. Also, someone had unplugged the charger while the Dell was running (when exactly: to fill in).
- Is the unplug to blame? Probably not:
  - On a laptop, pulling the charger switches to battery. Nothing happens until the battery is empty: roughly 4 hours at ~5 W idle with the 80% charge limit.
  - An empty battery = a power cut. ext4 keeps its own journal (a log of changes in progress, not the same thing as `journalctl`), so the next boot tidies up. The last few seconds of writes can be lost. The hardware isn't harmed, and it doesn't normally make later shutdowns hang.
  - The real risk of a power cut, or of holding the power button: cutting an update off halfway. `dpkg --audit` checks for that.
- Where shutdown can stop (the last lines on the Dell's screen):

| Last thing on screen | Where it's stuck | Safe move |
|---|---|---|
| `A stop job is running for <name> (1min 10s / 1min 30s)` | A service won't stop. systemd waits up to 90 s per service, then kills it and carries on. | Wait for the countdown |
| `A stop job is running for Unattended Upgrades Shutdown (... / 30min)` | An automatic update is finishing. Its unit file allows 30 minutes (`TimeoutStopSec=1800`, see `systemctl cat unattended-upgrades`). | Wait. Never force it off: a cut-off update can leave packages half-installed. |
| `reboot: Restarting system` / `reboot: Power down` | Linux has finished and every disk is already unmounted. The hardware didn't restart / switch off. | Hold the power button ~10 s |
| A frozen `[  OK  ]` line, nothing for 5+ minutes | The last steps in between: unmounting disks, or a driver shutting its device down | Photo, then hold the power button |

- Checks after the next boot:

```bash
journalctl --list-boots | tail -n 4      # last 4 boots, first and last log time of each
journalctl -b -1 -n 40 --no-pager        # the previous boot's last 40 lines: what it was doing when it stopped
journalctl -k -b | grep -i ext4          # "recovery complete" = tidied up after an unclean stop (normal). "error" = a problem.
dpkg --audit                             # half-installed packages. No output = fine.
upower -b | grep -E "state|percentage"   # charging / pending-charge / fully-charged = charger in. discharging = not.
```

  - The stuck boot further back than `-1`? Use its `IDX` from `--list-boots`.
  - The journal stops writing just before the very end of shutdown, so the last steps only ever show on the screen. Watch one reboot with the lid open (`Shift` wakes the screen) and photograph where it stops.
- Lead, only if the screen ends at `reboot: Restarting system`: a similar Ubuntu 26.04 report (Nov 2026) where reboot hung after `apt upgrade` and the kernel option `reboot=pci,force` fixed it. Testable without GRUB, until the next boot: `echo pci | sudo tee /sys/kernel/reboot/type`, `echo 1 | sudo tee /sys/kernel/reboot/force`, then `sudo reboot`.
- Update (Dec 23, screen during a "reboot"): it isn't a slow shutdown. The kernel crashed, and kdump took over.

```text
[ ...] Code: ... <0b> 07 31 d2 31 f6 31 ff c3 ...      <- the tail of a crash report (an "oops")
[ ...] RSP: ... RAX: ... CR2: ffffcd71c1280000         <- CPU registers. CR2 = the address it failed to read
[ ...] note: (udev-worker)[589] exited with irqs disabled
       Job kdump-tools-dump.service/start running (11s / no limit)
       kdump-tools[849]: * kdump-tools: saved vmcore in /var/crash/202612231909
       Job kdump-tools-dump.service/start running (1min 31s / no limit)   <- stuck here
```

| Term | Meaning |
|---|---|
| Oops | The kernel hit a bug in itself or a driver. The report names the function (`RIP:` line) and the chain of calls that led there (`Call Trace:`). Those lines scrolled off the screen; only the register dump at the end was visible. |
| Kernel panic | A crash the kernel can't continue from. Normally the machine just freezes. |
| kdump | Ubuntu Server (on by default since 24.10) keeps a small second kernel loaded in reserved RAM. When the main kernel panics, it starts that one, which saves the crashed memory (`vmcore`) and its last messages (`dmesg.<date>`) to `/var/crash/<date>/`, then reboots. |
| `udev-worker` | The process that loads drivers for hardware as it's found. An oops there = a driver crashed while starting up. |
| `no limit` | That job has no timeout, so waiting doesn't help. |

- So the "stuck reboot" was: main kernel crashes (Dec 23, 19:09) → kdump kernel starts, saves the dump → a driver oopses in the kdump kernel too, and it never finishes rebooting. The dump was already saved, so holding the power button was safe.
- Read the crash, after a normal boot:

```bash
ls -l /var/crash/                                            # one folder per crash, named by date and time
sudo ls -l /var/crash/202612231909/                          # dmesg.<date> (text) and dump.<date> (the memory image)
sudo tail -n 80 /var/crash/202612231909/dmesg.202612231909   # the crashed kernel's last messages: BUG / Oops / RIP / Call Trace / panic
```

  - No `dmesg.*` file? Pull the messages out of the dump: `sudo makedumpfile --dump-dmesg /var/crash/202612231909/dump.202612231909 ~/crash-dmesg.txt`, then `tail -n 80 ~/crash-dmesg.txt`.
  - The dumps can be hundreds of MB each. Delete them once the cause is found.
- Stuck at `kdump-tools-dump.service ... (no limit)`: it never moves on by itself. Hold the power button ~10 s, then press it again to start.
- If every boot crashes into kdump again: start the previous kernel. Tap `Esc` right after the Dell logo to show the GRUB menu (UEFI machine), then "Advanced options for Ubuntu" → the second, older kernel (not "recovery mode"). Tapped too often and got a `grub>` prompt? Type `normal` and `Enter`. `uname -r` afterwards shows which kernel is running.
- After the forced restart (Dec 23), `ssh dell` worked. `cat /proc/cmdline`:

```text
BOOT_IMAGE=/vmlinuz-7.0.0-56-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro crashkernel=2G-4G:320M,4G-32G:512M,...
```

  - `vmlinuz-7.0.0-56-generic` = the kernel file that booted. Normal kernel, no `reset_devices` (that one marks the kdump kernel).
  - `root=/dev/mapper/ubuntu--vg-ubuntu--lv ro` = where `/` lives (my LVM volume), mounted read-only first, then switched to read-write once the disk check is done.
  - `crashkernel=...,4G-32G:512M,...` = RAM held back for the kdump kernel, by size of RAM. With 8 GB the rule `4G-32G:512M` applies: 512 MB the normal system never uses. Matters for the Phase 3 RAM budget.
- Crash report found (Dec 23, 19:22). One crash folder (`202612231909`, 135 MB dump + 100 KB dmesg) plus `linux-image-7.0.0-56-generic-202612231909.crash` (Ubuntu's bug-report copy). The end of `dmesg.202612231909`:

```text
[    8.298298] Call Trace:
[    8.298301]  ? nv50_instobj_rd32+0x15/0x20 [nouveau]
[    8.298456]  gp102_acr_wpr_patch+0xc5/0x1f0 [nouveau]
[    8.298565]  nvkm_acr_oneinit+0x404/0x690 [nouveau]
...
[    8.300323]  nouveau_drm_probe+0xc8/0x1f0 [nouveau]
...
[    8.300777]  load_module+0x855/0x960
[    8.300966] CR2: ffffc9d381900000
```

- Reading it:
  - Read the Call Trace bottom-up: a module was being loaded (`load_module`), it probed a PCI device (`nouveau_drm_probe`), and crashed inside `gp102_acr_wpr_patch` → `nv50_instobj_rd32` (a read from the graphics card's memory). `[nouveau]` = the module each function belongs to.
  - `nouveau` = the open-source driver for NVIDIA graphics cards. So the Dell has an NVIDIA GPU next to the Intel one (`i915`). `gp102_...` = code for NVIDIA's Pascal generation.
  - `[    8.29...]` = 8 s after boot. The crash happens while starting up, not while shutting down. "Stuck at reboot" = the shutdown worked, the next boot crashed at 8 s, kdump caught it, and kdump's own kernel then hung.
  - Not the unplug, not failing hardware: a driver bug, in the kernel that came with the updates (`7.0.0-56`). It doesn't hit every boot (the 19:18 boot came up fine).
  - A headless server never uses the NVIDIA card. The screen is driven by the Intel GPU. So the fix is to stop `nouveau` loading at all.
- Fix: the kernel option `modprobe.blacklist=nouveau` (same GRUB routine as the AER Step 3):

```bash
lspci -nn | grep -iE "vga|3d"             # look first: Intel + NVIDIA lines
lsmod | grep nouveau                      # is it loaded in this boot?
grep CMDLINE /etc/default/grub
sudo cp /etc/default/grub /etc/default/grub.bak
sudo nano /etc/default/grub               # GRUB_CMDLINE_LINUX_DEFAULT="modprobe.blacklist=nouveau"
sudo update-grub
sudo reboot
cat /proc/cmdline                         # modprobe.blacklist=nouveau listed
lsmod | grep nouveau                      # no output = not loaded
```

  - `modprobe.blacklist=<module>`: the kernel passes it to the module loader, which then refuses to load that module at boot. Works without rebuilding the initramfs.
  - Undo: `sudo cp /etc/default/grub.bak /etc/default/grub`, `sudo update-grub`, `sudo reboot`.
- Applied (Dec 23, ~19:30): `lspci` → `00:02.0 Intel UHD Graphics 620` and `01:00.0 3D controller: NVIDIA GP108M [GeForce MX150]`. `nouveau` was loaded. Edited `/etc/default/grub` with `vi` (not checked with `grep` afterwards), `update-grub` found two kernels: `7.0.0-56` (new) and `7.0.0-48` (previous). Then `sudo reboot` → stuck again.
- One-time boot option from the GRUB menu, if the saved setting doesn't take: `Esc` after the Dell logo → highlight the first Ubuntu entry → `e` → go to the line starting with `linux /vmlinuz-...` → add ` modprobe.blacklist=nouveau` at its end → `Ctrl + X` (or `F10`) to boot. Only this boot, nothing is saved.
- Dec 23: booted fine from the Dell `F12` menu → Ubuntu, without the GRUB menu (`Esc` didn't bring it up). Not yet proof: the crash only hits some boots. Proof = `modprobe.blacklist=nouveau` in `/proc/cmdline` and nothing from `lsmod | grep nouveau`.
- Confirmed (Dec 23): `/proc/cmdline` lists `modprobe.blacklist=nouveau`, `/etc/default/grub` has `GRUB_CMDLINE_LINUX_DEFAULT="modprobe.blacklist=nouveau"` (the `vi` edit did save), and `lsmod | grep nouveau` prints nothing. The NVIDIA driver no longer loads.
- Status: fixed, reboot test to do. Reboot 3 times in a row: every one should come back with `ssh dell`. After that, delete the dump: `sudo rm -r /var/crash/202612231909`.

Sources: [unattended-upgrades unit file (`TimeoutStopSec=1800`)](https://github.com/mvo5/unattended-upgrades/blob/master/debian/unattended-upgrades.service), [it waits up to 30 min at shutdown](https://unix.stackexchange.com/questions/596397/will-reboot-command-wait-for-unattended-upgrade-to-complete), [don't interrupt it](https://askubuntu.com/questions/1112009/18-04-a-stop-job-is-running-for-unattended-upgrades-shutdown), [Ubuntu 26.04 reboot hang, `reboot=pci,force`](https://discourse.ubuntu.com/t/reboot-hangs/91165).

---

## Ideas for later

Inspiration from home lab setups. Revisit after Phase 4, once I know what the hardware can handle.

- Docker dashboard: Arcane or Portainer (web UI for containers)
- Monitoring: Prometheus + Grafana (Phase 6)
- Safe remote access: Tailscale (private VPN, no port forwarding needed)
- Network ad blocker: Pi-hole
- Personal cloud / media: Nextcloud, Jellyfin, Navidrome
- Virtualization: Proxmox VE (needs plenty of RAM, replaces Ubuntu as the base OS)
- RAM upgrade: the i5-8250U supports up to 32 GB DDR4. Check how many slots the Dell has and what's in them with `sudo dmidecode -t memory`. Going to 16 GB would make VMs and heavier stacks realistic.
- The 1 TB `sda` disk: once its old contents are checked, use it for backups, Docker volumes or media.
