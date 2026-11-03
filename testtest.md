# lab7-domain-join
 
## Objective
 
Join web01 (RockyOS) to the `yourname.local` Active Directory domain with realmd and sssd, so Linux accounts come from the same central directory as the Windows machines.
 
## Pre-requisite
 
- web01 set up, with a DNS A record on ad02 — see [[lab7|Apache Lab]] Steps 1–6
- web01's DNS server must be **10.0.5.6** (ad02), set in `nmtui` — see [[lab3|lab3 - Linux]] Step 4
- ⚠️ Time zones must match on ad02 and web01 or the join will fail
## Step 1: Check the time on web01
 
- `timedatectl`
- Confirm the time zone and clock match ad02 (Eastern — see [[lab2|Lab 02 - DNS - ADDS Role]] Step 3)
- If the time zone is wrong: `sudo timedatectl set-timezone America/New_York`
## Step 2: Install the domain join packages
 
- `sudo dnf install -y realmd sssd adcli oddjob oddjob-mkhomedir samba samba-common samba-common-tools krb5-workstation`
- `adcli` is required — the join fails with "Necessary packages are not installed" without it
## Step 3: Start the home-directory helper
 
- `sudo systemctl enable --now oddjobd`
- This creates a home folder the first time a domain user logs in
## Step 4: Check web01 can find the domain
 
- `realm discover YOURNAME.LOCAL`
- It should list the domain details
- If it can't find it, check DNS (`10.0.5.6`) and the time (Step 1)
## Step 5: Join the domain
 
- Domain name in **capitals**:
```
sudo realm join --user=firstname.lastname-adm@YOURNAME.LOCAL YOURNAME.LOCAL
```
- Enter the domain admin password when prompted (not the local Linux password)
## Step 6: Confirm the join
 
- `realm list`
- It should show `yourname.local` with the details of the join
## Step 7: Log in as a domain user
 
- Log out of web01 completely
- Log back in over PuTTY or SSH with the domain attached to the username:
  - PuTTY login as: `firstname.lastname@yourname.local`
  - PowerShell: `ssh firstname.lastname@yourname.local@web01-yourname`
- Run:
  - `id`
  - `whoami`
  - `pwd`
## Step 8: Confirm web01 in Active Directory (on ad02)
 
- **Server Manager** → **Tools** → **Active Directory Users and Computers**
- Expand **yourname.local** → click the **Computers** folder
- **WEB01-YOURNAME** should appear automatically — don't add it by hand
## Observations
 
## Issues / Troubleshooting
 
- `realm discover` / `realm join` can't find the domain — web01's DNS isn't pointing at ad02
- Join fails with an authentication or Kerberos error — the clocks or time zones don't match
- `Could not chdir to home directory` at login — run `sudo authselect enable-feature with-mkhomedir` and `sudo systemctl restart oddjobd`, then log in again
- Login rejected for a domain user — use the full `user@domain` form, not just the short name
## Conclusion
 