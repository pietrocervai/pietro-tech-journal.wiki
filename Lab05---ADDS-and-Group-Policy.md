# lab5
 
## Objective
 
Create an OU structure in AD, add users/groups/computers to it, then build and scope Group Policy objects (one User-level, one Computer-level) and verify they apply correctly.
 
## Pre-requisite
 
- Lab 4 complete and stable
- ⚠️ Firm due date on this lab — current VM infrastructure gets replaced before next class, no extensions
## Step 1: Open Active Directory Users and Computers
 
- On ad01: **Server Manager** → **Tools** → **Active Directory Users and Computers**
## Step 2: Create the SYS255 OU
 
- Right-click **yourname.local** → **New** → **Organizational Unit**
- Name: `SYS255`
## Step 3: Create child OUs inside SYS255
 
- Right-click **SYS255** → **New** → **Organizational Unit** — repeat 3 times for:
  - `Accounts`
  - `Computers`
  - `Groups`
## Step 4: Create users inside SYS255\Accounts
 
- Right-click **Accounts** → **New** → **User** — repeat for:
  - `alice`
  - `bob`
  - `charlie`
- Set a password for each
- Uncheck **"User must change password at next logon"** (lab purposes only — in real environments, leave this checked)
## Step 5: Move wks01 into SYS255\Computers
 
- Go to the default **Computers** container (yourname.local\Computers)
- Drag **WKS01-YOURNAME** into **SYS255\Computers**
## Step 6: Create the custom-desktop security group
 
- Right-click **SYS255\Groups** → **New** → **Group**
- Group name: `custom-desktop`
- Group scope: **Global**
- Group type: **Security**
## Step 7: Add Alice and Bob to custom-desktop (not Charlie)
 
- Double-click **custom-desktop** → **Members** tab → **Add...**
- Add `alice` and `bob`
- Click **OK** → **Apply**
## Step 8: Open Group Policy Management
 
- **Server Manager** → **Tools** → **Group Policy Management**
## Step 9: Create the User-level GPO
 
- Expand **Forest → Domains → yourname.local → SYS255**
- Right-click **SYS255** → **Create a GPO in this domain, and Link it here...**
- Name: `sys255-desktop`
## Step 10: Scope the GPO — add custom-desktop to Security Filtering
 
- Click **sys255-desktop** → **Scope** tab
- Under **Security Filtering**, click **Add...**
- Add `custom-desktop`
## Step 11: Remove Authenticated Users from Security Filtering
 
- Select **Authenticated Users** in the same list → click **Remove**
- A warning pops up about Domain Computers needing read access — click **OK** to dismiss (we fix this properly in the next step)
## Step 12: Add Domain Computers to Security Filtering
 
- Click **Add...** again
- Add `Domain Computers`
- This gives computers read access (needed for policy processing) while only `custom-desktop` members get it applied to them
## Step 13: Deny Domain Computers from applying the policy
 
- Click **Delegation** tab → **Advanced**
- Select **Domain Computers**
- Under **Permissions for Domain Computers**, find **Apply group policy**
- Check the **Deny** box (not Allow)
- Click **Apply** → **OK**
## Step 14: Edit the GPO — remove the Recycle Bin
 
- Right-click **sys255-desktop** → **Edit**
- Navigate to: **User Configuration → Policies → Administrative Templates → Desktop → Desktop**
- Double-click **Remove Recycle Bin icon from desktop**
- Select **Enabled** (yes, "Enabled" here means the removal *is* enforced — the wording is backwards from what you'd expect)
- Click **Apply** → **OK**
- Close the Group Policy Management Editor
## Step 15: Test as Alice on wks01
 
- Log into wks01 as `alice` (domain account, not `-adm`)
- Desktop should have **no Recycle Bin icon**
- Open PowerShell (regular, not elevated)
- Run: `gpresult /r`
## Step 16: Create the Computer-level GPO
 
- Back in Group Policy Management, right-click **SYS255\Computers** OU
- **Create a GPO in this domain, and Link it here...**
- Name: `DisableLastLogin`
## Step 17: Scope this GPO to Domain Computers
 
- Click **DisableLastLogin** → **Scope** tab
- Security Filtering: remove **Authenticated Users**, add **Domain Computers** (same pattern as Steps 10–12, but no Deny needed this time — we want it applied to all domain computers)
## Step 18: Edit the GPO — disable last logged-in username display
 
- Right-click **DisableLastLogin** → **Edit**
- Navigate to: **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**
- Double-click **Interactive logon: Don't display last signed-in**
- Check **Define this policy setting**
- Select **Enabled**
- Click **Apply** → **OK**
- Close the editor
## Step 19: Force policy update and verify (on wks01)
 
- Right-click **PowerShell** or **Command Prompt** → **Run as Administrator**
- ⚠️ Even logged in as `-adm`, you still need to elevate the shell itself — being a domain admin account doesn't auto-elevate your session
- Run: `gpupdate /force`
- Run: `gpresult /scope computer /r`
## Step 20: Confirm the login screen change
 
- Sign out of wks01 completely
- Look at the login screen — it should now show a generic **"Other user"** login prompt, not the last signed-in account's name/tile
## Step 21: Current network reference
 
### Devices, hostnames, IPs, services
 
| Device | Hostname | IP Address | Subnet Mask | Gateway | DNS | Role / Services |
|---|---|---|---|---|---|---|
| Firewall | fw1-pietro | WAN: 10.0.17.114 / LAN: 10.0.5.2 | /24 | WAN gw: 10.0.17.2 | 8.8.8.8 (WAN) | pfSense — routing + firewall between WAN and LAN |
| Domain Controller | ad01-pietro | 10.0.5.5 | 255.255.255.0 | 10.0.5.2 | 127.0.0.1 (self) | AD DS (pietro.local), DNS server, GPO management |
| DHCP Server | dhcp01-pietro | 10.0.5.3 | 255.255.255.0 | 10.0.5.2 | 10.0.5.5 | RockyOS — DHCP service (scope 10.0.5.101–10.0.5.125) |
| Workstation | wks01-pietro | 10.0.5.101–125 (DHCP-assigned) | 255.255.255.0 | 10.0.5.2 | 10.0.5.5 | Windows 10 — domain-joined client to pietro.local |
 
### Cabling / network segments
 
- **WAN segment** — connects fw01's net0 (WAN interface) to the school's upstream network (Champlain's CYBER network, 192.168.4.0/24). This is the "outside" cable — assigned WAN IP: **10.0.17.114**
- **LAN segment (10.0.5.0/24)** — the internal cable/bridge (SYS-255-0X-LAN-pietro.cervai) connecting fw01's net1, ad01, dhcp01, and wks01 all together on the same internal network. This is the "inside" cable — everything here talks to each other directly, and reaches the internet only by routing through fw01
### Default credentials (lab environment)
 
| System | Username | Password | Notes |
|---|---|---|---|
| Rocky VMs | root | Ch@mpl@1n!26 | |
| Rocky VMs (alt) | champuser | Ch@mpl@1n!26 | if present |
| Xubuntu VMs | champuser | Ch@mpl@1n!26 | |
| Ubuntu Servers | champuser | Ch@mpl@1n!26 | |
| OPNsense | root | Ch@mpl@1n!26 | |
| pfSense | admin | pfsense | |
| Windows 11 | champuser | Ch@mpl@1n!26 | |
| Server 2022 | Administrator | Ch@mpl@1n!26 or Ch@mpl@1n!25 | password change occurs upon login |
| VyOS | vyos | Ch@mpl@1n!26 | |
| Kali Linux | champuser | Ch@mpl@1n!26 | |
 
### My assignment
 
- Network username: `pietro.cervai`
- Assigned WAN IP: **10.0.17.114**
## Observations
