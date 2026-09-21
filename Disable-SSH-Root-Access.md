# lab4-2

## Objective

Disable SSH root login on dhcp01, prove it's blocked, and investigate how the block is logged.

## Pre-requisite

- Access to dhcp01 — see [[lab4|Lab04 - DHCP]] Step 3 for connecting (PuTTY or PowerShell SSH)

## Step 1: Become root

- `sudo -i`

## Step 2: Back up the SSH config

- `cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`

## Step 3: Edit the SSH config

- `vi /etc/ssh/sshd_config`
- Find the line: `#PermitRootLogin yes` (or similar, may already be uncommented)
- Change it to:
```
PermitRootLogin no
```
- Save and quit: `Esc` → `:wq`

## Step 4: Restart the SSH service

- `systemctl restart sshd`
- ⚠️ This won't drop your current session, but any *new* connection attempt uses the new config

## Step 5: Attempt root login from wks01 (should fail)

**Option A — PuTTY:**
- Host: `dhcp01-yourname`, Port 22, SSH
- Login as: `root`
- Enter root's password
- Expect: connection refused / "Access denied" — no shell given

**Option B — PowerShell SSH:**
- `ssh root@dhcp01-yourname`
- Enter password when prompted
- Expect: **Permission denied, please try again** (repeats, then closes after 3 attempts)


## Step 6: Find the failure in the logs

There are two common places to check:

**Location 1 — journalctl (systemd journal for sshd):**
- `journalctl -u sshd | grep -i "failed"`

**Location 2 — /var/log/btmp:**
- `last /var/log/btmp`


## Step 7: Find root's UID

- `id root`
- Or: `cat /etc/passwd | grep root`

### Logic
- Root's UID is **0** — this is fixed on every Linux system, UID 0 always means root/superuser, regardless of username
- `PermitRootLogin no` in `sshd_config` doesn't check UID directly — it specifically blocks the SSH daemon from allowing the **username** `root` to authenticate over SSH at all, before password/key checking even matters

## Difference between
- `/var/log/btmp` — binary log file specifically for **failed login attempts** across the system (viewed with `lastb`, not `cat`, since it's not plain text)
  - `journalctl -u sshd` — the systemd journal specifically for the **sshd service's** own logged output (all connection attempts, not just failures, and not limited to logins — includes service start/stop/restart events too)
