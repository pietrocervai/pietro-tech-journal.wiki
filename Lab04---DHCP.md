# lab4

## Objective

Install and configure Linux DHCP service on dhcp01, then verify wks01 receives a dynamic IP correctly and capture the DHCP exchange in Wireshark.

## Pre-requisite

- Lab 3 complete, environment stable/snapshotted

## Step 1: Disable IE Enhanced Security Configuration (on ad01)

- On ad01: **Server Manager** → **Local Server**
- Click the **IE Enhanced Security Configuration** link (shows "On")
- Set **Administrators** to **Off**
- Click **OK**

## Step 2: Download + install PuTTY (on ad01)

- Open Internet Explorer on ad01
- Go to the official PuTTY download page
- Download the 64-bit MSI installer
- Run the installer, accept defaults

Note: PowerShell SSH also works as an alternative (used in previous labs) — PuTTY just gives copy/paste support and multiple windows. Use whichever is more reliable for you.

## Step 3: Connect to dhcp01

**Option A — PuTTY:**
- Open PuTTY
- Host Name: `dhcp01-yourname`
- Port: `22`
- Connection type: **SSH**
- Click **Open**
- Login as your named user, enter password

**Option B — PowerShell SSH (from ad01):**
- `ssh yourusername@dhcp01-yourname`

## Step 4: Install DHCP service

- `sudo dnf install -y dhcp-server`

## Step 5: Back up + edit DHCP config

- `sudo -i`
- `cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak`
- `vi /etc/dhcp/dhcpd.conf`
- Below the comments, add:
```
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "yourname.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.101 10.0.5.125;
}
```
- Save and quit vi: press `Esc`, type `:wq`, press Enter

## Step 6: Start the DHCP service

- `systemctl start dhcpd`
- `systemctl status dhcpd` — confirm "active (running)"
- If it fails, check `dhcpd.conf` syntax for typos

## Step 7: Enable DHCP service to start at boot

- `systemctl enable dhcpd`
- ⚠️ Skipping this means the service won't survive a reboot

## Step 8: Open the firewall for DHCP

- `firewall-cmd --list-all` — check current allowed services
- `firewall-cmd --add-service=dhcp --permanent`
- `firewall-cmd --reload`
- `firewall-cmd --list-all` — confirm `dhcp` now appears in services list
- ⚠️ Don't forget `--permanent`, and don't forget to `--reload` after

## Step 9: Exit elevated session

- `exit` (leaves root, back to your named user)
- `exit` again (leaves SSH/PuTTY session)

## Step 10: Switch wks01 to dynamic IP (DHCP client)

- On wks01: Network icon → Network & Internet settings → Change adapter options → right-click Ethernet → Properties (same path as [[lab1|Lab01 - FW and Win Client]] Step 11)
- Double-click **Internet Protocol Version 4 (TCP/IPv4)**
- Select **Obtain an IP address automatically**
- Select **Obtain DNS server address automatically**
- Click **OK** → **Close**

## Step 11: Verify wks01 got a DHCP lease

- Open PowerShell (same path as [[lab1|Lab01 - FW and Win Client]] Step 15)
- Run: `ipconfig /all`
- Confirm:
  - DHCP Server: **10.0.5.3**
  - IPv4 Address: first IP in your scope (**10.0.5.101**)
  - Domain name, subnet mask, gateway all correct

*(Deliverable 1 — screenshot of ipconfig /all output)*

## Step 12: Confirm the lease on dhcp01's side

- SSH/PuTTY into dhcp01
- Run: `sudo cat /var/log/messages | grep -i wks01-yourname`
- Confirm IP, hostname, and MAC address match what you saw in Step 11

*(Deliverable 2 — screenshot showing DHCPOFFER/DHCPREQUEST/DHCPACK log lines)*

## Step 13: Start Wireshark capture on wks01

- Open Wireshark
- Start capture on the **Ethernet0** adapter

## Step 14: Release and renew DHCP lease while capturing

- Log in as your admin (-adm) power user on wks01
- Open PowerShell
- Run: `ipconfig /release`
- Run: `ipconfig /renew`
- Run: `ipconfig /all` to confirm new lease

## Step 15: Stop capture and filter DHCP traffic

- Stop the Wireshark capture
- Apply filter: `udp.port==67`
- You should see 4 messages: **Discover, Offer, Request, ACK**
- Click through each to review source/destination IP (layer 3) and MAC (layer 2)

*(Deliverable 3 — screenshot showing all 4 DHCP messages in the packet list)*

## Step 16: Change DHCP lease times (leveling up)

- Back on dhcp01: `sudo -i`
- `vi /etc/dhcp/dhcpd.conf`
- Add/edit these lines inside the subnet block:
```
default-lease-time 3600;
max-lease-time 14400;
```
- Save and quit: `Esc` → `:wq`
- Restart the service: `systemctl restart dhcpd`
- Confirm it's running: `systemctl status dhcpd`

*(Deliverable 4 — two screenshots: the new config lines + status confirming the restart)*

## Step 17: Tech journal — explore 3 more DHCP-related items

- Research 3 additional DHCP concepts/options not covered above (e.g. DHCP relay, reservations, option 66/67, lease renewal timers T1/T2)
- Capture or find related packets in Wireshark for each if possible
- Write notes in your journal
