# lab7
 
## Objective
 
Build web01 (RockyOS), lock down root SSH, install and configure Apache (httpd) with PHP, then join web01 to the `yourname.local` Active Directory domain.
 
## Pre-requisite
 
- Week 06 environment working (fw02, ad02, dhcp02, wks02) — see [[assess1-fw|Assessment - fw02]], [[assess2-ad|Assessment - ad02]], [[assess3-dhcp|Assessment - dhcp02]], [[assess4-wks|Assessment - DHCP Service]]
- PuTTY installed on ad02 — see [[lab4|Lab04 - DHCP]] Steps 1–3
- ⚠️ Time zones must match on ad02 and web01 or the domain join will fail
## web01 requirements
 
| Setting | Value |
|---|---|
| Hostname | `web01-yourname` |
| IP address | **10.0.5.10** /24 |
| Gateway | **10.0.5.2** |
| DNS | **10.0.5.6** (ad02) |
| Search domain | `yourname.local` |
| User | Named sudo user (wheel group) |
 
## Step 1: Snapshot web01 before powering on
 
- Proxmox web UI → click **web01** VM
- Click **Snapshots** tab → **Take Snapshot** → name it → **Create**
## Step 2: Set web01 network adapter
 
- **Hardware** tab → double-click **Network Device**
- Bridge dropdown → select your section's LAN (same as [[assess1-fw|Assessment - fw02]] Step 3)
- Click **OK**
## Step 3: Power on, configure networking
 
- Click **Start** → **Console** → log in with the default credentials
- Same as [[lab3|lab3 - Linux]] Step 4: `sudo nmtui`
  - Edit a connection → IPv4 **Manual**
  - Addresses: **10.0.5.10/24**
  - Gateway: **10.0.5.2**
  - DNS servers: **10.0.5.6**
  - Search domains: `yourname.local`
  - Set system hostname: `web01-yourname`
- `sudo systemctl restart NetworkManager` (or `sudo reboot` if the hostname doesn't apply)
## Step 4: Create the named sudo user
 
- Same as [[lab3|lab3 - Linux]] Step 5:
  - `sudo useradd -G wheel yourusername`
  - `sudo passwd yourusername`
- Log out, log back in as your new user
## Step 5: Add DNS A + PTR records for web01 (on ad02)
 
- **Server Manager** → **Tools** → **DNS Manager**
- **Forward Lookup Zones** → **yourname.local** → right-click → **New Host (A or AAAA)...**
- Name: `web01-yourname`
- IP address: **10.0.5.10**
- Check **"Update associated pointer (PTR) record"** → **Add Host**
- Same as [[lab2|Lab 02 - DNS - ADDS Role]] Steps 8 and 10
## Step 6: Install nslookup on web01
 
- `nslookup` isn't installed by default on Rocky
- `sudo dnf install -y bind-utils`
## Step 7: Disable root SSH login
 
- Same as [[lab4-2|Disable SSH Root Access]] Steps 1–4:
  - `sudo -i`
  - `cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`
  - `vi /etc/ssh/sshd_config`
  - Find `#PermitRootLogin prohibit-password` → remove the `#` → change it to:
```
PermitRootLogin no
```
  - Save and quit: `Esc` → `:wq`
  - `systemctl restart sshd`
- Log out (`exit` twice) and log back in over SSH so the new hostname takes hold in the session
## Step 8: Connect from ad02 and run the checks
 
- On ad02, open PuTTY (Host: `web01-yourname`, Port 22, SSH) or PowerShell: `ssh yourusername@web01-yourname`
- Log in as your named sudo user
- Elevate to root:
  - `sudo -i`
- Check DNS (grepping the hostname so only that line shows):
  - `nslookup 10.0.5.10 | grep name`
- Check internet (grepping the line with the results):
  - `ping -c1 champlain.edu | grep packet`
- Note: if wks02 has no DHCP lease for some reason, give it a temporary static IP (outside the 150–175 scope, e.g. 10.0.5.100, gateway 10.0.5.2, DNS 10.0.5.6) — same as [[lab1|Lab01 - FW and Win Client]] Step 11
*(Deliverable 1 — screenshot of your console login as the named sudo user, your elevation to root, the `nslookup 10.0.5.10 | grep name` output, and the `ping -c1 champlain.edu | grep packet` output, with the hostname showing)*
 
## Step 9: Install Apache
 
- As root (or with `sudo`):
- `dnf install -y httpd`
## Step 10: Open the firewall for web traffic
 
- Pick **one method** — services (easier) or ports. Either way, open **both** HTTP (port 80) and HTTPS (port 443):
  - `firewall-cmd --add-service=http --permanent`
  - `firewall-cmd --add-service=https --permanent`
  - OR: `firewall-cmd --add-port=80/tcp --permanent` and `firewall-cmd --add-port=443/tcp --permanent`
- `firewall-cmd --reload`
- `firewall-cmd --list-all`
- Confirm `http` and `https` appear under services (or `80/tcp 443/tcp` under ports)
- ⚠️ Don't forget `--permanent` and `--reload`
*(Deliverable 2 — screenshot of the `firewall-cmd --list-all` output)*
 
## Step 11: Enable and start httpd
 
- `systemctl enable httpd`
- `systemctl start httpd`
- `systemctl status httpd` — confirm "active (running)"
- ⚠️ Forgetting `enable` means Apache won't come back after a reboot
## Step 12: Browse to web01 from wks02
 
- On wks02: open a browser → go to `http://web01-yourname`
- You should see the default Apache test page
- Scroll down and read the message to administrators — it tells you which file to delete
*(Deliverable 3 — screenshot of wks02 browsing to web01 by hostname, with the VM banner visible)*
 
## Step 13: Remove the welcome page and add your own
 
- On web01 as root:
- `rm /etc/httpd/conf.d/welcome.conf`
- `systemctl restart httpd`
- `cd /var/www/html`
- Create the page with your hostname in it:
  - `echo "<h1>Welcome to web01-yourname</h1>" > index.html`
  - OR use `vi index.html` (press `i` to type, `Esc` then `:wq` to save)
- `cat index.html` to confirm
- On wks02, refresh `http://web01-yourname` — you should see your message
*(Deliverable 4 — screenshot showing the VM name and your page browsed by hostname)*
 
## Step 14: Install PHP
 
- `dnf install -y php`
- Note: the lab PDF's screenshot uses `yum` — on Rocky use `dnf` (same as [[lab4|Lab04 - DHCP]])
- Restart Apache so it picks up PHP:
  - `systemctl restart httpd`
## Step 15: Create a PHP page
 
- `cd /var/www/html`
- Create `index.php`:
```
cat > /var/www/html/index.php << 'EOF'
<?php
echo "HELLO SYS255</br>";
for($x=1; $x <= 10; $x++)
{
  echo "X is now: $x</br>";
}
?>
EOF
```
- You can change the message (for example, add your hostname) or write your own script
- `cat /var/www/html/index.php` to confirm the code
## Step 16: Browse to the PHP page
 
- On wks02: `http://web01-yourname/index.php`
- ⚠️ Use the hostname, not the IP
- If you see the PHP source code printed as text instead of the output, PHP isn't loaded — re-check Step 14 and restart httpd again
*(Deliverable 5 — screenshot showing both the PHP code (`cat /var/www/html/index.php`) and the rendered page, accessed by hostname)*
 
## Step 17: Check the time on web01 and ad02
 
- On web01: `timedatectl`
- Confirm the time zone and clock match ad02 (Eastern, from [[lab2|Lab 02 - DNS - ADDS Role]] Step 3)
- If the time zone is wrong: `sudo timedatectl set-timezone America/New_York`
## Step 18: Install the domain join packages
 
- `sudo dnf install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`
- If `realm join` later complains about missing tools, also install: `sudo dnf install -y adcli krb5-workstation samba-common-tools`
- Start the home-directory helper so domain users get a home folder:
  - `sudo systemctl enable --now oddjobd`
## Step 19: Join web01 to the domain
 
- Confirm web01 can find the domain: `realm discover YOURNAME.LOCAL`
- Join (domain name in **capitals**):
```
sudo realm join --user=firstname.lastname-adm@YOURNAME.LOCAL YOURNAME.LOCAL
```
- Enter the domain admin password when prompted
- Confirm: `realm list`
- If it fails, check that DNS is `10.0.5.6` and that the clocks match (Step 17)
## Step 20: Log in as a domain user
 
- Log out of web01 completely
- Log back in over PuTTY or SSH as a named domain user — domain accounts log in with the domain attached:
  - PuTTY login as: `firstname.lastname@yourname.local`
  - PowerShell: `ssh firstname.lastname@yourname.local@web01-yourname`
- Run:
  - `id`
  - `whoami`
  - `pwd`
- If you get "Could not chdir to home directory", run as your sudo user: `sudo authselect enable-feature with-mkhomedir` and `sudo systemctl restart oddjobd`, then log in again
*(Deliverable 6 — screenshot of the domain login via PuTTY or SSH to web01 showing `id`, `whoami` and `pwd`)*
 
## Step 21: Confirm web01 in Active Directory (on ad02)
 
- **Server Manager** → **Tools** → **Active Directory Users and Computers**
- Expand **yourname.local** → click the **Computers** folder
- **WEB01-YOURNAME** should appear automatically — don't add it by hand
*(Deliverable 7 — screenshot of Active Directory Users and Computers showing web01)*