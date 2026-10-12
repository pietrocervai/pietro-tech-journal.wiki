# lab6
 
## Objective
 
Build FS01 (Windows Server Core) as a file server, manage it remotely from ad02 with RSAT, create a Sales share locked to a security group, and map it with Group Policy.
 
## Pre-requisite
 
- Week 06 assessment environment working (fw02, ad02, dhcp02, wks02) — see [[assess1-fw|Assessment - fw02]], [[assess2-ad|Assessment - ad02]], [[assess3-dhcp|Assessment - dhcp02]], [[assess4-wks|Assessment - DHCP Service]]
- ⚠️ All Windows systems must be on the same time zone with accurate time — Windows authentication breaks if clocks drift apart
## FS01 requirements
 
| Setting | Value |
|---|---|
| Hostname | `FS01-yourname` |
| Domain | `yourname.local` (FQDN: `fs01-yourname.yourname.local`) |
| IP address | **10.0.5.8** |
| Subnet mask | 255.255.255.0 |
| Gateway | **10.0.5.2** |
| DNS | **10.0.5.6** (ad02) |
 
## Step 1: Set fs01 network adapter
 
- Proxmox web UI → click **fs01** VM → **Hardware** tab
- Double-click **Network Device**
- Bridge dropdown → select your section's LAN (same as [[assess1-fw|Assessment - fw02]] Step 3)
- Click **OK**
## Step 2: Power on and set the local Administrator password
 
- Click **Start** → **Console**
- Server Core prompts you to set a password for the **local Administrator** (not the domain admin — it isn't joined yet)
- Write down the username and password you set
## Step 3: Open sconfig
 
- At the command line: `sconfig`
- It may already open automatically on Server Core
## Step 4: Set the static IP
 
- Type **8** → Enter (Network Settings)
- Select your adapter by its **NIC Index** (usually `1`)
- Type **1** → Enter (Set Network Adapter Address)
- Type **S** (Static)
- IP address: **10.0.5.8**
- Subnet mask: **255.255.255.0**
- Default gateway: **10.0.5.2**
- Back at the adapter menu, type **2** → Enter (Set DNS Servers)
- Preferred DNS: **10.0.5.6**
- Alternate DNS: leave blank
- Type **4** → Enter (Return to Main Menu)
- Note: FS01 may get a DHCP address at first — servers with well-known services need a **static** IP that never changes
## Step 5: Check date and time
 
- In sconfig, type **9** → Enter (Date and Time)
- Confirm time zone is **Eastern** and the clock matches ad02
## Step 6: Rename the server
 
- In sconfig, type **2** → Enter (Computer Name)
- Enter: `FS01-yourname`
- Choose **Yes** to restart when prompted
## Step 7: Set Windows Update settings
 
- After reboot, run `sconfig` again
- Type **5** → Enter (Windows Update Settings)
- Leave on **Manual** (or set as your instructor wants)
- Type **6** → Enter (Download and Install Updates) only if you want updates now — optional, can take a while
## Step 8: Join the domain
 
- In sconfig, type **1** → Enter (Domain/Workgroup)
- Type **D** (Domain)
- Enter domain name: `yourname.local`
- When asked for credentials: `yourname\firstname.lastname-adm` + password
- It may sit for a couple of minutes — wait
- If asked to change the computer name, choose **No** (already set in Step 6)
- Choose **Yes** to restart
## Step 9: Log in with the domain admin account
 
- On the FS01 login screen → **Other user**
- Username: `yourname\firstname.lastname-adm`
- Enter password
## Step 10: Show sconfig after setup
 
- Run `sconfig`
- Confirm the main menu shows:
  - Domain: `yourname.local`
  - Computer Name: `FS01-yourname`
  - Network showing your static settings
*(Deliverable 1 — screenshot of sconfig after setting the network, computer name, update settings, and joining the domain)*
 
## Step 11: Check DNS records for fs01 (on ad02)
 
- **Server Manager** → **Tools** → **DNS Manager**
- **Forward Lookup Zones** → **yourname.local** → look for `fs01-yourname` → **10.0.5.8**
- Reverse Lookup Zone → look for the PTR for 10.0.5.8
- If either is missing, add them the same way as [[lab2|Lab 02 - DNS - ADDS Role]] Steps 8 and 10
## Step 12: Install RSAT File Services tools (on ad02)
 
- Log into ad02 as `firstname.lastname-adm`
- **Server Manager** → **Manage** → **Add Roles and Features**
- Click **Next** through Before You Begin, Installation Type (Role-based), Server Selection, Server Roles
- On **Features**: expand **Remote Server Administration Tools** → **Role Administration Tools** → **File Services Tools**
- Check **File Services Tools** (the parent box)
- Check **File Server Resource Manager Tools** underneath it
- Leave DFS Management Tools and Services for Network File System Management Tools unchecked
- Click **Next** → **Install** → **Close**
- Note: RSAT is a **Feature**, not a Role
## Step 13: Add FS01 to All Servers (on ad02)
 
- **Server Manager** → left sidebar → **All Servers**
- Top menu → **Manage** → **Add Servers**
- **Active Directory** tab → search `fs01` → select it → click the arrow to add it → **OK**
- FS01 should now appear next to AD02 in the server list
*(Deliverable 2 — screenshot from AD02 showing you have access to both FS01 and AD02)*
 
## Step 14: Build the OU structure (on ad02)
 
- **Server Manager** → **Tools** → **Active Directory Users and Computers**
- Right-click **yourname.local** → **New** → **Organizational Unit** → name: `SYS255`
- Right-click **SYS255** → **New** → **Organizational Unit** — repeat 3 times for:
  - `Computers`
  - `Users`
  - `Groups`
## Step 15: Create the Sales-Users group
 
- Right-click **SYS255\Groups** → **New** → **Group**
- Group name: `Sales-Users`
- Group scope: **Global**
- Group type: **Security**
- Click **OK**
## Step 16: Create Bob and Alice
 
- Right-click **SYS255\Users** → **New** → **User** — repeat for:
  - `bob`
  - `alice`
- Set a password for each
- Uncheck **"User must change password at next logon"** (lab only)
- Do **not** add either to Domain Admins — standard domain users
## Step 17: Add Alice to Sales-Users
 
- Double-click **Sales-Users** → **Members** tab → **Add...**
- Type `alice` → **Check Names** → **OK**
- Click **Apply** → **OK**
- Bob is **not** added
## Step 18: Install the File Server role on FS01 (from ad02)
 
- **Server Manager** on ad02 → **Manage** → **Add Roles and Features**
- Installation Type → **Role-based or feature-based installation**
- Server Selection → **Select a server from the server pool** → pick **fs01-yourname**
- Server Roles → expand **File and Storage Services** → **File and iSCSI Services**
- Check **File Server**
- Check **File Server Resource Manager** (adds management options — click **Add Features** if prompted)
- Click **Next** → **Install** → **Close**
## Step 19: Open the firewall for remote FSRM management (on fs01)
 
- Log into fs01 → get to the command prompt (type `exit` out of sconfig if needed, or `15` → Exit to Command Line)
- Run (type the straight quotes yourself — don't copy curly quotes from a document):
```
netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
```
- Confirm it reports rules updated
## Step 20: Test FSRM connection (on ad02)
 
- **Server Manager** → **Tools** → **File Server Resource Manager**
- Right-click **File Server Resource Manager (Local)** → **Connect to Another Computer...**
- Enter `fs01-yourname` → **OK**
- Also check: **Server Manager** → **File and Storage Services** → **Servers** → both ad02 and fs01 should be listed
- Make sure the VM banner is visible in the screenshot
*(Deliverable 3 — screenshot of FSRM connected to fs01 with the VM banner visible)*
 
## Step 21: Create the Sales share (from ad02)
 
- **Server Manager** → **File and Storage Services** → **Shares**
- **TASKS** dropdown (top right) → **New Share...**
- Select **SMB Share - Quick** → **Next**
- Server: select **fs01-yourname**; leave the volume selection alone → **Next**
- Share name: `Sales`
- Take note of the **Local path** and **Remote path** shown on this page
- **Next** through Configure Share Settings
## Step 22: Set permissions on the share
 
- On the **Permissions** page → click **Customize permissions...**
- **Share** tab:
  - Select **Everyone** → **Remove**
  - Click **Add...** → **Select a principal** → type `Sales-Users` → **Check Names** → **OK**
  - Permissions: **Full Control** → **OK**
- **Permissions** (NTFS) tab:
  - Click **Add...** → select `Sales-Users` → **Full control** → **OK**
- Click **OK** → **Next** → **Create** → **Close**
- Remember: Share permissions apply only over the network, NTFS permissions apply locally and remotely — when both are set, the **most restrictive wins**
## Step 23: Test as Alice (on wks02)
 
- Sign out of wks02 → **Other user**
- Username: `alice@yourname` + password
- **File Explorer** → address bar → `\\fs01-yourname\Sales` → Enter
- Create a new text file inside → confirm it saves
- Open it back up → confirm you can read it
- Now repeat the test from the command line: Start → type `cmd` → Enter
- Write a file into the share:
```
echo hello from alice > \\fs01-yourname\Sales\alice.txt
```
- Read it back:
```
type \\fs01-yourname\Sales\alice.txt
```
- List the share:
```
dir \\fs01-yourname\Sales
```
- Check the permissions on the share's folder:
```
icacls \\fs01-yourname\Sales
```
- In the icacls output, look for `Sales-Users` with `(F)` (Full control)
*(Deliverable 4, part 1 — screenshot showing Alice can read and write in `\\fs01-yourname\Sales`, including the cmd echo/type/icacls output)*
 
## Step 24: Test as Bob (on wks02)
 
- Sign out → **Other user** → `bob@yourname` + password
- File Explorer → address bar → `\\fs01-yourname\Sales` → Enter
- Expect: **access denied** — Bob can't read or write
- Now repeat the test from the command line: Start → type `cmd` → Enter
- Try to write a file into the share:
```
echo hello from bob > \\fs01-yourname\Sales\bob.txt
```
- Try to list the share:
```
dir \\fs01-yourname\Sales
```
- Try to check the permissions:
```
icacls \\fs01-yourname\Sales
```
- All three should fail with **Access is denied** — Bob isn't in Sales-Users and Everyone was removed from the share in Step 22, so he's refused at the share level before NTFS permissions even matter
*(Deliverable 4, part 2 — screenshot showing Bob cannot read or write in `\\fs01-yourname\Sales`, including the cmd Access is denied errors)*
 
## Step 25: Create the drive-map GPO (on ad02)
 
- **Server Manager** → **Tools** → **Group Policy Management**
- Expand **Forest → Domains → yourname.local**
- Right-click **SYS255** → **Create a GPO in this domain, and Link it here...**
- Name: `Map-S-Drive`
## Step 26: Scope it to Sales-Users
 
- Click **Map-S-Drive** → **Scope** tab
- Security Filtering: select **Authenticated Users** → **Remove** (click OK on the warning)
- Click **Add...** → `Sales-Users` → **OK**
- Click the **Delegation** tab → **Add...** → type `Authenticated Users` → **OK** → leave only **Read** checked (so the computer can still read the policy) → **OK**
## Step 27: Add the drive mapping
 
- Right-click **Map-S-Drive** → **Edit**
- Navigate to: **User Configuration → Preferences → Windows Settings → Drive Maps**
- Right-click in the right pane → **New** → **Mapped Drive**
- Action: **Create**
- Location: `\\fs01-yourname\Sales`
- Check **Reconnect**
- Drive Letter: **Use:** `S:`
- Click **Apply** → **OK**
- Close the editor
## Step 28: Test the GPO as Alice (on wks02)
 
- Sign out and back in as `alice@yourname` (a full sign-out — user policy applies at login)
- Open PowerShell → run: `gpupdate /force`
- Run: `gpresult /r`
- Confirm **Map-S-Drive** appears under **Applied Group Policy Objects**
- Open **File Explorer** → **This PC** → confirm the **S:** drive is mapped to Sales
*(Deliverable 5 — two screenshots: the gpresult output showing Map-S-Drive applied, and the mapped S: drive in This PC)*