# lab2

## Objective

Set up ad01 (Windows Server 2022) as a Domain Controller + DNS server for 10.0.5.0/24, then join wks01 to the new domain.

## Pre-requisite

- wks01 must be able to ping champlain.edu via gateway 10.0.5.2 — see [[lab1]] Steps 15–16

## Step 1: Set ad01 network adapter

- Proxmox web UI → click **ad01** VM → **Hardware** tab
- Double-click **Network Device**
- Bridge dropdown → select your section's LAN (same as [[lab1]] Step 3)
- Click **OK**

## Step 2: Set local Administrator password on ad01

- Power on ad01, open Console
- During/at first setup screen: skip Product Key ("Do this later")
- Set Administrator password when prompted
- ⚠️ Remember it — this becomes the Domain Administrator password after Step 6

## Step 3: Configure ad01 host + network

- Start menu → **Server Manager** (or it opens automatically)
- Left sidebar → **Local Server**
- Click the **Ethernet0** link (next to "Ethernet0" property) to open network settings
  - OR: click network icon (bottom-right taskbar) → Network & Internet settings → Change adapter options → right-click Ethernet → Properties
- Double-click **Internet Protocol Version 4 (TCP/IPv4)**
- Use the following IP address:
  - IP: **10.0.5.5**
  - Subnet mask: **255.255.255.0**
  - Gateway: **10.0.5.2**
- Use the following DNS server:
  - Preferred DNS: **10.0.5.2**
- Click **OK** → **Close**
- If "Discoverable" popup appears → click **Yes**
- Back in Local Server page:
  - Click **Time zone** link → set to **(UTC-05:00) Eastern Time (US & Canada)**
  - Click **Computer name** link → **Change...** → type `ad01-yourname` → OK → Restart Now

*(Picture: Local Server properties after reboot)*

## Step 4: Verify networking on ad01

- Right-click **Start** → **Windows PowerShell**
- Run: `whoami`
- Run: `ping google.com`

*(Picture: PowerShell output)*

## Step 5: Install AD DS role

- **Server Manager** → top menu → **Manage** → **Add Roles and Features**
- Click **Next** through "Before You Begin" and "Installation Type" (leave default: Role-based)
- "Server Selection" → leave default (your server selected) → **Next**
- "Server Roles" → check **Active Directory Domain Services**
- Popup appears → click **Add Features**
- Click **Next** through "Features", "AD DS" info page
- "Confirmation" page → check **Restart the destination server automatically if required**
- Click **Yes** on the confirmation popup
- Click **Install**

*(Picture: Add Roles wizard mid-install)*

## Step 6: Promote server to Domain Controller

- In **Server Manager**, click the flag/notification icon (top bar, near search)
- Click **"Promote this server to a domain controller"** in the notification
- Deployment Configuration page → select **Add a new forest**
- Root domain name: `yourname.local`
- Click **Next**
- Domain Controller Options page → set a **DSRM password** (only used for directory recovery)
- Click **Next** through DNS Options (ignore the delegation warning — expected for .local domains), Additional Options, Paths
- Review Options → **Next**
- Prerequisites Check → **Install**
- Server reboots automatically

Note: after reboot you log in as **Domain Administrator**, not Local Administrator — same account name ("Administrator"), different scope. Domain Admin = whole AD domain. Local Admin = one machine only.

## Step 7: Check DNS settings changed on ad01

- Open **Server Manager** → **Local Server** → click Ethernet0 link → Properties → double-click IPv4
- Confirm Preferred DNS now shows **127.0.0.1**

*(Picture: DNS forwarders + IPv4 properties)*

## Step 8: Add DNS A record for fw01

- **Server Manager** → top menu → **Tools** → **DNS Manager**
- Left sidebar → expand your server → **Forward Lookup Zones** → **yourname.local**
- Right-click **yourname.local** → **New Host (A or AAAA)...**
- Name: `fw01-yourname`
- IP address: **10.0.5.2**
- Check **"Update associated pointer (PTR) record"**
- Click **Add Host** (a warning about the reverse zone may appear — click OK, expected)

*(Picture: New Host dialog)*

## Step 9: Create reverse lookup zone

- In DNS Manager, right-click **Reverse Lookup Zones** → **New Zone...**
- Click Next through defaults (Primary zone, Replicate to all DNS servers, IPv4)
- Network ID: `10.0.5`
- Click Next → Next (Allow dynamic updates: leave default or select "Allow both") → **Finish**

## Step 10: Re-create the PTR record for fw01

- Forward Lookup Zones → yourname.local → double-click the **fw01-yourname** host record
- Check **"Update associated pointer (PTR) record"**
- Click **Apply** → **OK**

*(Picture: fw01 Properties + reverse lookup zone showing PTR entries)*

## Step 11: Create domain admin user

- DNS Manager → close it
- **Server Manager** → **Tools** → **Active Directory Users and Computers**
- Expand **yourname.local** → right-click **Users** → **New** → **User**
- First name / Last name → fill in
- User logon name: `first.lastname-adm`
- Click **Next**
- Set password → uncheck **"User must change password at next logon"**
- Click **Next** → **Finish**
- Right-click the new user → **Add to a group...**
- Type `Domain Admins` → **Check Names** → **OK**

*(Picture: New Object - User dialog + Add to group dialog)*

## Step 12: Create regular (non-admin) domain user

- Same as Step 11, but:
  - Logon name: `first.lastname` (no `-adm`)
  - Do **not** add to Domain Admins group

*(Picture: Users list showing both accounts)*

Note: avoid logging in with the shared "Administrator" account going forward — use your named accounts for accountability.

## Step 13: Point wks01's DNS to ad01

- On wks01: click network icon (bottom-right) → Network & Internet settings → Change adapter options → right-click Ethernet → Properties (same path as [[lab1]] Step 11)
- Double-click IPv4 → change **Preferred DNS server** from 10.0.5.2 to **10.0.5.5**
- Click **OK** → **Close**
- ⚠️ Important: a system must point to the domain's DNS server before joining, or the join will fail

*(Picture: wks01 IPv4 properties)*

## Step 14: Test name resolution on wks01

- Open PowerShell (same path as [[lab1]] Step 15)
- Run: `nslookup 10.0.5.2`
- Run: `nslookup fw01-yourname`
- Run: `ping fw01-yourname.yourname.local`
- Run: `ping yourname.local`
- Note: plain `ping fw01-yourname` (unqualified) still fails until domain-joined — expected

*(Picture: PowerShell nslookup/ping output)*

## Step 15: Rename wks01 (if not already done)

- See [[lab1]] Step 9 — use name `wks01-yourname`

## Step 16: Join wks01 to the domain

- File Explorer → right-click **This PC** → **Properties** → **Change Settings** → **Change...**
- Select **Domain** radio button → type `yourname` (or `yourname.local`)
- Click **OK**
- When prompted, enter credentials: `firstname.lastname-adm` + password (from Step 11)
- Wait for **"Welcome to the yourname domain"** message → **OK**
- Click **OK** on restart prompt → **Restart Now**

*(Picture: Computer Name/Domain Changes + Welcome dialog)*

## Step 17: Confirm computer joined (on ad01)

- **Active Directory Users and Computers** → expand yourname.local → click **Computers** folder
- Should auto-show **WKS01-YOURNAME**
- Don't add computer entries manually — AD adds them automatically on join

*(Picture: Computers folder showing wks01 — Deliverable 1)*


## Step 19: Log into wks01 with domain account

- On wks01 login screen, click **Other user**
- Username: `firstname.lastname@yourname` (regular account, NOT the -adm account)
- Enter password → confirm you're signing into the Domain, not the local workstation

