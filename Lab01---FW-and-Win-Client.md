# lab1

## Objective

Set up virtual firewall (fw01) and Windows client (wks01) so they can reach each other and the internet.

## Step 1: Check network plan

*(Picture: architecture diagram)*

## Step 2: Set fw01 net0 = WAN

- Proxmox web UI → left sidebar → click your node
- Click **fw01** VM
- Click **Hardware** tab
- Double-click **Network Device (net0)**
- Bridge dropdown → select your section's **WAN** (e.g. SYS-255-01-WAN)
- Click **OK**
- Note down the MAC address shown in this same window

*(Picture: net0 settings)*

## Step 3: Set fw01 net1 = LAN

- Same VM → **Hardware** tab
- Double-click **Network Device (net1)**
- Bridge dropdown → select your section's **LAN** (e.g. SYS-255-01-LAN-yourname)
- Click **OK**
- Note down this MAC address too

*(Picture: net1 settings)*

## Step 4: Power on fw01, open console

- Select fw01 VM → click **Start** (top right)
- Click **Console** in left menu (or **>_ Console**)

*(Picture: pfSense console menu)*

## Step 5: Assign interfaces

- In console, type **1** → Enter (Assign Interfaces)
- Compare MAC addresses shown to the ones written down in Steps 2–3
- When asked about VLANs → press Enter (no)
- Type the WAN interface name (e.g. vtnet0) when prompted for WAN
- Type the LAN interface name (e.g. vtnet1) when prompted for LAN
- Confirm with **y**

## Step 6: Set WAN IP

- Type **2** → Enter (Set interface IP address)
- Type **1** (WAN)
- DHCP? → type **n**
- Enter your assigned WAN IP (from Canvas Network Assignments)
- Subnet bit count: **24**
- Upstream gateway: **10.0.17.2**
- IPv6? → press Enter to skip
- DHCP server on WAN? → **n**
- Revert to HTTP? → **n**

## Step 7: Set LAN IP

- Type **2** → Enter again
- Type **2** (LAN)
- DHCP? → **n**
- IP: **10.0.5.2**
- Subnet bit count: **24**
- Upstream gateway → press Enter (none, LAN is the gateway)
- IPv6? → press Enter to skip
- DHCP server on LAN? → **n**
- Revert to HTTP? → **n**

## Step 8: Set wks01 network adapter = LAN

- Proxmox web UI → click **wks01** VM
- **Hardware** tab → double-click **Network Device**
- Bridge dropdown → select same LAN as Step 3
- Click **OK**

*(Picture: wks01 network settings)*

## Step 9: Rename wks01

- On wks01 desktop, open **File Explorer**
- Right-click **This PC** (left sidebar) → **Properties**
- Click **Change Settings** (right side, under Computer name)
- Click **Change...** button
- Computer name field → type `wks01-yourfirstname`
- Click **OK** → OK again → **Restart Now**

## Step 10: Create new local admin account

- Start menu → search **Settings** → **Accounts** → **Family & other users**
- Click **Add someone else to this PC**
- Click **I don't have this person's sign-in information** → **Add a user without a Microsoft account**
- Enter username + password
- Click the new account → **Change account type** → set to **Administrator**
- Sign out → sign into the new account

## Step 11: Set wks01 static IP

- Click network icon (bottom-right taskbar) → **Network & Internet settings**
- Click **Change adapter options**
- Right-click **Ethernet** → **Properties**
- Double-click **Internet Protocol Version 4 (TCP/IPv4)**
- Select **Use the following IP address**:
  - IP address: **10.0.5.100**
  - Subnet mask: **255.255.255.0**
  - Default gateway: **10.0.5.2**
- Select **Use the following DNS server addresses**:
  - Preferred DNS: **10.0.5.2**
- Click **OK** → **Close**

*(Picture: IPv4 properties window)*

## Step 12: Log into pfSense web GUI

- On wks01, open a browser → go to **https://10.0.5.2**
- Click through/accept the certificate warning
- Username: **admin**
- Password: same one set on console in Step 6/7 setup

*(Picture: pfSense login page)*

## Step 13: Run setup wizard

- After login, wizard starts automatically (or Skip if it doesn't show — go to **System → Setup Wizard**)
- General Information page:
  - Hostname: `fw1-yourfirstname`
  - Domain: `yourfirstname.local`
  - Primary DNS: **8.8.8.8**
- Configure WAN Interface page:
  - Under **RFC1918 Networks**, uncheck **"Block private networks from entering via WAN"**
- Set Root Password page:
  - Enter a password you'll remember
- Click **Next** through remaining pages → **Finish**



