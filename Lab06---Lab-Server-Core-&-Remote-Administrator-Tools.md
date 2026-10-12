<html><head></head><body><h1>lab6</h1>
<h2>Objective</h2>
<p>Build FS01 (Windows Server Core) as a file server, manage it remotely from ad02 with RSAT, create a Sales share locked to a security group, and map it with Group Policy.</p>
<h2>Pre-requisite</h2>
<ul>
<li>Week 06 assessment environment working (fw02, ad02, dhcp02, wks02) — see [[assess1-fw|Assessment - fw02]], [[assess2-ad|Assessment - ad02]], [[assess3-dhcp|Assessment - dhcp02]], [[assess4-wks|Assessment - DHCP Service]]</li>
<li>⚠️ All Windows systems must be on the same time zone with accurate time — Windows authentication breaks if clocks drift apart</li>
</ul>
<h2>FS01 requirements</h2>

Setting | Value
-- | --
Hostname | FS01-yourname
Domain | yourname.local (FQDN: fs01-yourname.yourname.local)
IP address | 10.0.5.8
Subnet mask | 255.255.255.0
Gateway | 10.0.5.2
DNS | 10.0.5.6 (ad02)


<h2>Step 1: Set fs01 network adapter</h2>
<ul>
<li>Proxmox web UI → click <strong>fs01</strong> VM → <strong>Hardware</strong> tab</li>
<li>Double-click <strong>Network Device</strong></li>
<li>Bridge dropdown → select your section's LAN (same as [[assess1-fw|Assessment - fw02]] Step 3)</li>
<li>Click <strong>OK</strong></li>
</ul>
<h2>Step 2: Power on and set the local Administrator password</h2>
<ul>
<li>Click <strong>Start</strong> → <strong>Console</strong></li>
<li>Server Core prompts you to set a password for the <strong>local Administrator</strong> (not the domain admin — it isn't joined yet)</li>
<li>Write down the username and password you set</li>
</ul>
<h2>Step 3: Open sconfig</h2>
<ul>
<li>At the command line: <code>sconfig</code></li>
<li>It may already open automatically on Server Core</li>
</ul>
<h2>Step 4: Set the static IP</h2>
<ul>
<li>Type <strong>8</strong> → Enter (Network Settings)</li>
<li>Select your adapter by its <strong>NIC Index</strong> (usually <code>1</code>)</li>
<li>Type <strong>1</strong> → Enter (Set Network Adapter Address)</li>
<li>Type <strong>S</strong> (Static)</li>
<li>IP address: <strong>10.0.5.8</strong></li>
<li>Subnet mask: <strong>255.255.255.0</strong></li>
<li>Default gateway: <strong>10.0.5.2</strong></li>
<li>Back at the adapter menu, type <strong>2</strong> → Enter (Set DNS Servers)</li>
<li>Preferred DNS: <strong>10.0.5.6</strong></li>
<li>Alternate DNS: leave blank</li>
<li>Type <strong>4</strong> → Enter (Return to Main Menu)</li>
<li>Note: FS01 may get a DHCP address at first — servers with well-known services need a <strong>static</strong> IP that never changes</li>
</ul>
<h2>Step 5: Check date and time</h2>
<ul>
<li>In sconfig, type <strong>9</strong> → Enter (Date and Time)</li>
<li>Confirm time zone is <strong>Eastern</strong> and the clock matches ad02</li>
</ul>
<h2>Step 6: Rename the server</h2>
<ul>
<li>In sconfig, type <strong>2</strong> → Enter (Computer Name)</li>
<li>Enter: <code>FS01-yourname</code></li>
<li>Choose <strong>Yes</strong> to restart when prompted</li>
</ul>
<h2>Step 7: Set Windows Update settings</h2>
<ul>
<li>After reboot, run <code>sconfig</code> again</li>
<li>Type <strong>5</strong> → Enter (Windows Update Settings)</li>
<li>Leave on <strong>Manual</strong> (or set as your instructor wants)</li>
<li>Type <strong>6</strong> → Enter (Download and Install Updates) only if you want updates now — optional, can take a while</li>
</ul>
<h2>Step 8: Join the domain</h2>
<ul>
<li>In sconfig, type <strong>1</strong> → Enter (Domain/Workgroup)</li>
<li>Type <strong>D</strong> (Domain)</li>
<li>Enter domain name: <code>yourname.local</code></li>
<li>When asked for credentials: <code>yourname\firstname.lastname-adm</code> + password</li>
<li>It may sit for a couple of minutes — wait</li>
<li>If asked to change the computer name, choose <strong>No</strong> (already set in Step 6)</li>
<li>Choose <strong>Yes</strong> to restart</li>
</ul>
<h2>Step 9: Log in with the domain admin account</h2>
<ul>
<li>On the FS01 login screen → <strong>Other user</strong></li>
<li>Username: <code>yourname\firstname.lastname-adm</code></li>
<li>Enter password</li>
</ul>
<h2>Step 10: Show sconfig after setup</h2>
<ul>
<li>Run <code>sconfig</code></li>
<li>Confirm the main menu shows:
<ul>
<li>Domain: <code>yourname.local</code></li>
<li>Computer Name: <code>FS01-yourname</code></li>
<li>Network showing your static settings</li>
</ul>
</li>
</ul>
<p><em>(Deliverable 1 — screenshot of sconfig after setting the network, computer name, update settings, and joining the domain)</em></p>
<h2>Step 11: Check DNS records for fs01 (on ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → <strong>Tools</strong> → <strong>DNS Manager</strong></li>
<li><strong>Forward Lookup Zones</strong> → <strong>yourname.local</strong> → look for <code>fs01-yourname</code> → <strong>10.0.5.8</strong></li>
<li>Reverse Lookup Zone → look for the PTR for 10.0.5.8</li>
<li>If either is missing, add them the same way as [[lab2|Lab 02 - DNS - ADDS Role]] Steps 8 and 10</li>
</ul>
<h2>Step 12: Install RSAT File Services tools (on ad02)</h2>
<ul>
<li>Log into ad02 as <code>firstname.lastname-adm</code></li>
<li><strong>Server Manager</strong> → <strong>Manage</strong> → <strong>Add Roles and Features</strong></li>
<li>Click <strong>Next</strong> through Before You Begin, Installation Type (Role-based), Server Selection, Server Roles</li>
<li>On <strong>Features</strong>: expand <strong>Remote Server Administration Tools</strong> → <strong>Role Administration Tools</strong> → <strong>File Services Tools</strong></li>
<li>Check <strong>File Services Tools</strong> (the parent box)</li>
<li>Check <strong>File Server Resource Manager Tools</strong> underneath it</li>
<li>Leave DFS Management Tools and Services for Network File System Management Tools unchecked</li>
<li>Click <strong>Next</strong> → <strong>Install</strong> → <strong>Close</strong></li>
<li>Note: RSAT is a <strong>Feature</strong>, not a Role</li>
</ul>
<h2>Step 13: Add FS01 to All Servers (on ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → left sidebar → <strong>All Servers</strong></li>
<li>Top menu → <strong>Manage</strong> → <strong>Add Servers</strong></li>
<li><strong>Active Directory</strong> tab → search <code>fs01</code> → select it → click the arrow to add it → <strong>OK</strong></li>
<li>FS01 should now appear next to AD02 in the server list</li>
</ul>
<p><em>(Deliverable 2 — screenshot from AD02 showing you have access to both FS01 and AD02)</em></p>
<h2>Step 14: Build the OU structure (on ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → <strong>Tools</strong> → <strong>Active Directory Users and Computers</strong></li>
<li>Right-click <strong>yourname.local</strong> → <strong>New</strong> → <strong>Organizational Unit</strong> → name: <code>SYS255</code></li>
<li>Right-click <strong>SYS255</strong> → <strong>New</strong> → <strong>Organizational Unit</strong> — repeat 3 times for:
<ul>
<li><code>Computers</code></li>
<li><code>Users</code></li>
<li><code>Groups</code></li>
</ul>
</li>
</ul>
<h2>Step 15: Create the Sales-Users group</h2>
<ul>
<li>Right-click <strong>SYS255\Groups</strong> → <strong>New</strong> → <strong>Group</strong></li>
<li>Group name: <code>Sales-Users</code></li>
<li>Group scope: <strong>Global</strong></li>
<li>Group type: <strong>Security</strong></li>
<li>Click <strong>OK</strong></li>
</ul>
<h2>Step 16: Create Bob and Alice</h2>
<ul>
<li>Right-click <strong>SYS255\Users</strong> → <strong>New</strong> → <strong>User</strong> — repeat for:
<ul>
<li><code>bob</code></li>
<li><code>alice</code></li>
</ul>
</li>
<li>Set a password for each</li>
<li>Uncheck <strong>"User must change password at next logon"</strong> (lab only)</li>
<li>Do <strong>not</strong> add either to Domain Admins — standard domain users</li>
</ul>
<h2>Step 17: Add Alice to Sales-Users</h2>
<ul>
<li>Double-click <strong>Sales-Users</strong> → <strong>Members</strong> tab → <strong>Add...</strong></li>
<li>Type <code>alice</code> → <strong>Check Names</strong> → <strong>OK</strong></li>
<li>Click <strong>Apply</strong> → <strong>OK</strong></li>
<li>Bob is <strong>not</strong> added</li>
</ul>
<h2>Step 18: Install the File Server role on FS01 (from ad02)</h2>
<ul>
<li><strong>Server Manager</strong> on ad02 → <strong>Manage</strong> → <strong>Add Roles and Features</strong></li>
<li>Installation Type → <strong>Role-based or feature-based installation</strong></li>
<li>Server Selection → <strong>Select a server from the server pool</strong> → pick <strong>fs01-yourname</strong></li>
<li>Server Roles → expand <strong>File and Storage Services</strong> → <strong>File and iSCSI Services</strong></li>
<li>Check <strong>File Server</strong></li>
<li>Check <strong>File Server Resource Manager</strong> (adds management options — click <strong>Add Features</strong> if prompted)</li>
<li>Click <strong>Next</strong> → <strong>Install</strong> → <strong>Close</strong></li>
</ul>
<h2>Step 19: Open the firewall for remote FSRM management (on fs01)</h2>
<ul>
<li>Log into fs01 → get to the command prompt (type <code>exit</code> out of sconfig if needed, or <code>15</code> → Exit to Command Line)</li>
<li>Run (type the straight quotes yourself — don't copy curly quotes from a document):</li>
</ul>
<pre><code>netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
</code></pre>
<ul>
<li>Confirm it reports rules updated</li>
</ul>
<h2>Step 20: Test FSRM connection (on ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → <strong>Tools</strong> → <strong>File Server Resource Manager</strong></li>
<li>Right-click <strong>File Server Resource Manager (Local)</strong> → <strong>Connect to Another Computer...</strong></li>
<li>Enter <code>fs01-yourname</code> → <strong>OK</strong></li>
<li>Also check: <strong>Server Manager</strong> → <strong>File and Storage Services</strong> → <strong>Servers</strong> → both ad02 and fs01 should be listed</li>
<li>Make sure the VM banner is visible in the screenshot</li>
</ul>
<p><em>(Deliverable 3 — screenshot of FSRM connected to fs01 with the VM banner visible)</em></p>
<h2>Step 21: Create the Sales share (from ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → <strong>File and Storage Services</strong> → <strong>Shares</strong></li>
<li><strong>TASKS</strong> dropdown (top right) → <strong>New Share...</strong></li>
<li>Select <strong>SMB Share - Quick</strong> → <strong>Next</strong></li>
<li>Server: select <strong>fs01-yourname</strong>; leave the volume selection alone → <strong>Next</strong></li>
<li>Share name: <code>Sales</code></li>
<li>Take note of the <strong>Local path</strong> and <strong>Remote path</strong> shown on this page</li>
<li><strong>Next</strong> through Configure Share Settings</li>
</ul>
<h2>Step 22: Set permissions on the share</h2>
<ul>
<li>On the <strong>Permissions</strong> page → click <strong>Customize permissions...</strong></li>
<li><strong>Share</strong> tab:
<ul>
<li>Select <strong>Everyone</strong> → <strong>Remove</strong></li>
<li>Click <strong>Add...</strong> → <strong>Select a principal</strong> → type <code>Sales-Users</code> → <strong>Check Names</strong> → <strong>OK</strong></li>
<li>Permissions: <strong>Full Control</strong> → <strong>OK</strong></li>
</ul>
</li>
<li><strong>Permissions</strong> (NTFS) tab:
<ul>
<li>Click <strong>Add...</strong> → select <code>Sales-Users</code> → <strong>Full control</strong> → <strong>OK</strong></li>
</ul>
</li>
<li>Click <strong>OK</strong> → <strong>Next</strong> → <strong>Create</strong> → <strong>Close</strong></li>
<li>Remember: Share permissions apply only over the network, NTFS permissions apply locally and remotely — when both are set, the <strong>most restrictive wins</strong></li>
</ul>
<h2>Step 23: Test as Alice (on wks02)</h2>
<ul>
<li>Sign out of wks02 → <strong>Other user</strong></li>
<li>Username: <code>alice@yourname</code> + password</li>
<li><strong>File Explorer</strong> → address bar → <code>\\fs01-yourname\Sales</code> → Enter</li>
<li>Create a new text file inside → confirm it saves</li>
<li>Open it back up → confirm you can read it</li>
<li>Now repeat the test from the command line: Start → type <code>cmd</code> → Enter</li>
<li>Write a file into the share:</li>
</ul>
<pre><code>echo hello from alice &gt; \\fs01-yourname\Sales\alice.txt
</code></pre>
<ul>
<li>Read it back:</li>
</ul>
<pre><code>type \\fs01-yourname\Sales\alice.txt
</code></pre>
<ul>
<li>List the share:</li>
</ul>
<pre><code>dir \\fs01-yourname\Sales
</code></pre>
<ul>
<li>Check the permissions on the share's folder:</li>
</ul>
<pre><code>icacls \\fs01-yourname\Sales
</code></pre>
<ul>
<li>In the icacls output, look for <code>Sales-Users</code> with <code>(F)</code> (Full control)</li>
</ul>
<p><em>(Deliverable 4, part 1 — screenshot showing Alice can read and write in <code>\\fs01-yourname\Sales</code>, including the cmd echo/type/icacls output)</em></p>
<h2>Step 24: Test as Bob (on wks02)</h2>
<ul>
<li>Sign out → <strong>Other user</strong> → <code>bob@yourname</code> + password</li>
<li>File Explorer → address bar → <code>\\fs01-yourname\Sales</code> → Enter</li>
<li>Expect: <strong>access denied</strong> — Bob can't read or write</li>
<li>Now repeat the test from the command line: Start → type <code>cmd</code> → Enter</li>
<li>Try to write a file into the share:</li>
</ul>
<pre><code>echo hello from bob &gt; \\fs01-yourname\Sales\bob.txt
</code></pre>
<ul>
<li>Try to list the share:</li>
</ul>
<pre><code>dir \\fs01-yourname\Sales
</code></pre>
<ul>
<li>Try to check the permissions:</li>
</ul>
<pre><code>icacls \\fs01-yourname\Sales
</code></pre>
<ul>
<li>All three should fail with <strong>Access is denied</strong> — Bob isn't in Sales-Users and Everyone was removed from the share in Step 22, so he's refused at the share level before NTFS permissions even matter</li>
</ul>
<p><em>(Deliverable 4, part 2 — screenshot showing Bob cannot read or write in <code>\\fs01-yourname\Sales</code>, including the cmd Access is denied errors)</em></p>
<h2>Step 25: Create the drive-map GPO (on ad02)</h2>
<ul>
<li><strong>Server Manager</strong> → <strong>Tools</strong> → <strong>Group Policy Management</strong></li>
<li>Expand <strong>Forest → Domains → yourname.local</strong></li>
<li>Right-click <strong>SYS255</strong> → <strong>Create a GPO in this domain, and Link it here...</strong></li>
<li>Name: <code>Map-S-Drive</code></li>
</ul>
<h2>Step 26: Scope it to Sales-Users</h2>
<ul>
<li>Click <strong>Map-S-Drive</strong> → <strong>Scope</strong> tab</li>
<li>Security Filtering: select <strong>Authenticated Users</strong> → <strong>Remove</strong> (click OK on the warning)</li>
<li>Click <strong>Add...</strong> → <code>Sales-Users</code> → <strong>OK</strong></li>
<li>Click the <strong>Delegation</strong> tab → <strong>Add...</strong> → type <code>Authenticated Users</code> → <strong>OK</strong> → leave only <strong>Read</strong> checked (so the computer can still read the policy) → <strong>OK</strong></li>
</ul>
<h2>Step 27: Add the drive mapping</h2>
<ul>
<li>Right-click <strong>Map-S-Drive</strong> → <strong>Edit</strong></li>
<li>Navigate to: <strong>User Configuration → Preferences → Windows Settings → Drive Maps</strong></li>
<li>Right-click in the right pane → <strong>New</strong> → <strong>Mapped Drive</strong></li>
<li>Action: <strong>Create</strong></li>
<li>Location: <code>\\fs01-yourname\Sales</code></li>
<li>Check <strong>Reconnect</strong></li>
<li>Drive Letter: <strong>Use:</strong> <code>S:</code></li>
<li>Click <strong>Apply</strong> → <strong>OK</strong></li>
<li>Close the editor</li>
</ul>
<h2>Step 28: Test the GPO as Alice (on wks02)</h2>
<ul>
<li>Sign out and back in as <code>alice@yourname</code> (a full sign-out — user policy applies at login)</li>
<li>Open PowerShell → run: <code>gpupdate /force</code></li>
<li>Run: <code>gpresult /r</code></li>
<li>Confirm <strong>Map-S-Drive</strong> appears under <strong>Applied Group Policy Objects</strong></li>
<li>Open <strong>File Explorer</strong> → <strong>This PC</strong> → confirm the <strong>S:</strong> drive is mapped to Sales</li>
</ul>
<p><em>(Deliverable 5 — two screenshots: the gpresult output showing Map-S-Drive applied, and the mapped S: drive in This PC)</em></p>