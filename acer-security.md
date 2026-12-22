# Securing the Acer (the key to the Dell)

Why this matters: the Acer holds the private key that logs in to the Dell (`~/.ssh/id_ed25519_dell`). It has no passphrase, and `~/.ssh/config` does the rest. Since Lesson 7, `ssh dell-ts` works from anywhere through Tailscale. So anyone who can use my unlocked Windows session can get into the Dell from anywhere.

The config file is only shortcuts. The private key is the way in. Protect the key.

Related: [linux-doubts.md](linux-doubts.md) doubt #27, Phase 2 Lessons 2 and 7 in [linux-commands.md](linux-commands.md).

## Who can use the key today

| Who | Can use it? | Stopped by |
|---|---|---|
| Someone at my unlocked laptop | Yes | Screen lock, plus a passphrase on the key |
| Any program running as me (malware, AI tools) | Yes | A passphrase, plus the agent holding the key only while I work |
| An admin account on the Acer | Yes | Not having other admin accounts |
| Someone who steals the laptop, powered off | Yes, if the disk isn't encrypted (they take the disk out and read it) | Disk encryption |
| Another non-admin Windows account | No | Windows permissions (ACLs) |

Check the key's real permissions myself (PowerShell or Git Bash):

```text
icacls C:\Users\ACER\.ssh\id_ed25519_dell
```

- Expected: only `BUILTIN\Administrators`, `NT AUTHORITY\SYSTEM` and my own account. `F` = full control, `M` = modify (includes read).
- Git Bash's `ls -l` shows `-rw-r--r--` for the same file. That's an imitation of Linux permissions. The real permissions on Windows are the ACLs.

## Fix 1: Lock the screen

- `Win + L` every time I step away.
- Settings → Accounts → Sign-in options → "If you've been away, when should Windows require you to sign in again?" → When PC wakes up from sleep. Turn on Dynamic lock too, if my phone is paired over Bluetooth.
- Settings → System → Power → Screen and sleep: a short screen timeout (e.g. 5 minutes).
- A real password or PIN on the Windows account.

## Fix 2: A passphrase on the Dell key

Git Bash on the Acer:

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519_dell
```

- `-p` = change the passphrase. It asks for the old one (just `Enter`, there is none), then the new one twice.
- Only the file on the Acer changes (it gets encrypted). The public key on the Dell stays the same, so nothing needs changing there.
- Check: `ssh dell-ts` now asks `Enter passphrase for key ...`. That's the protection working.
- Forgot it later? The key can't be recovered. Make a new one and install it (Lesson 2, "Lesson 2 in Git Bash"), then delete the old line from the Dell's `authorized_keys`.

### Type it once per window: the Git Bash agent

ssh-agent holds the unlocked key in memory, so the passphrase is asked once per Git Bash window instead of every login.

1. Add to `~/.bashrc` on the Acer (`nano ~/.bashrc`):

```bash
# One ssh-agent per Git Bash window, stopped when the window closes
if [ -z "$SSH_AUTH_SOCK" ]; then
  eval "$(ssh-agent -s)" > /dev/null
  trap 'ssh-agent -k > /dev/null' EXIT
fi
```

2. Add `AddKeysToAgent yes` to both blocks in `~/.ssh/config`:

```text
Host dell
    HostName 192.168.1.8
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
    AddKeysToAgent yes

Host dell-ts
    HostName <dell-tailscale-ip>
    User atrocity
    IdentityFile ~/.ssh/id_ed25519_dell
    IdentitiesOnly yes
    AddKeysToAgent yes
```

3. Open a new Git Bash window. First `ssh dell-ts` asks the passphrase, later ones in that window don't. `ssh-add -l` lists the keys the agent holds. `ssh-add -D` empties it (do this before leaving the laptop).

- The agent dies with the window, so a closed window = the key is locked again.
- Windows' own ssh-agent service works with PowerShell's `ssh`, not Git Bash's. Keep to one of them.

## Fix 3: Encrypt the disk

- Settings → Privacy & security → Device encryption. On Windows Pro: Control Panel → BitLocker Drive Encryption.
- Check from an admin PowerShell: `manage-bde -status C:` → `Protection Status: Protection On`.
- Save the recovery key somewhere safe (the Microsoft account or a printout), not only on the laptop.
- Without encryption, anyone holding the laptop can read every file on it from another computer, the key included.

## Fix 4: If the laptop is lost or stolen

Cut both layers, from another device or the Dell's own keyboard:

1. Tailscale: admin console (`https://login.tailscale.com/admin/machines`) → `acer-alg` → `...` → Remove. The laptop can no longer reach the tailnet.
2. SSH: on the Dell, delete the `acer-to-dell` line from `~/.ssh/authorized_keys`:

```bash
ssh-keygen -lf ~/.ssh/authorized_keys     # one fingerprint per line
nano ~/.ssh/authorized_keys               # Ctrl + K on the acer-to-dell line, Ctrl + O, Enter, Ctrl + X
```

3. Change the Google / Microsoft / GitHub password of the Tailscale account, and the Windows account password.
4. Work access: tell the company, so they can remove the laptop's key from their servers.

Because a password-free login is impossible on the Dell (Lesson 2), removing the key line locks the lost laptop out completely.

## Tailscale key expiry on the Acer

Key expiry is disabled for both machines (Dec 23).

- Dell: should stay disabled. It runs unattended, and an expired login would cut it off.
- Acer: a trade-off. Enabled = a lost laptop falls off the tailnet by itself within 180 days, at the cost of one browser re-login every 180 days. Disabled = it stays in until I remove it (Fix 4, step 1).
- Switch it back on: admin console → `acer-alg` → `...` → Enable key expiry.

## Fix 5: The work key

The older `~/.ssh/id_ed25519` (Jan 5) is probably my work access, with the same exposure if it has no passphrase.

```bash
ssh-keygen -y -P "" -f ~/.ssh/id_ed25519 > /dev/null && echo "no passphrase" || echo "passphrase set"
```

- `-P ""` = try an empty passphrase. Success = the key has none.
- Adding one: `ssh-keygen -p -f ~/.ssh/id_ed25519`. The server side doesn't change. Check company policy first: some companies issue keys centrally.
- Never overwrite or delete this file: work logins depend on it.

## Checklist

- [ ] `Win + L` habit, lock on wake, short screen timeout
- [ ] Passphrase on `id_ed25519_dell` (`ssh-keygen -p`)
- [ ] Git Bash agent block in `~/.bashrc`, `AddKeysToAgent yes` in both Host blocks
- [ ] Disk encryption on, recovery key saved off the laptop
- [ ] Work key checked
- [ ] Know the lost-laptop steps (Fix 4)
- [ ] Decide on Tailscale key expiry for the Acer (currently disabled)
