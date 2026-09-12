<html><head></head><body><h1>lab3</h1>
<h2>Objective</h2>
<p>Configure dhcp01 (RockyOS/Linux) with networking, a privileged user, DNS records, and basic Linux command practice.</p>
<h2>Step 1: Snapshot dhcp01 before powering on</h2>
<ul>
<li>Proxmox web UI → click <strong>dhcp01</strong> VM</li>
<li>Click <strong>Snapshots</strong> tab</li>
<li>Click <strong>Take Snapshot</strong> → name it → <strong>Create</strong></li>
</ul>
<h2>Step 2: Set dhcp01 network adapter = LAN</h2>
<ul>
<li>Same as [[lab1]] Step 3 / [[lab2]] Step 1: Hardware tab → Network Device → Bridge → your section's LAN</li>
</ul>
<h2>Step 3: Power on dhcp01, open console</h2>
<ul>
<li>Select dhcp01 → <strong>Start</strong> → <strong>Console</strong></li>
</ul>
<h2>Step 4: Configure networking with nmtui</h2>
<ul>
<li>In console, log in (default creds likely provided by instructor)</li>
<li>Type: <code>sudo nmtui</code></li>
<li>Select <strong>Edit a connection</strong> → select your network interface → <strong>Edit</strong></li>
<li>Set:
<ul>
<li>IPv4 configuration: <strong>Manual</strong></li>
<li>Addresses: <strong>10.0.5.3/24</strong></li>
<li>Gateway: <strong>10.0.5.2</strong></li>
<li>DNS servers: <strong>10.0.5.5</strong></li>
<li>Search domains: <strong>yourname.local</strong></li>
</ul>
</li>
<li>Select <strong>OK</strong> → back at main menu, select <strong>Set system hostname</strong></li>
<li>Type: <code>dhcp01-yourname</code> → <strong>OK</strong></li>
<li>Select <strong>Quit</strong></li>
<li>Restart networking: <code>sudo systemctl restart NetworkManager</code></li>
<li>Reboot if hostname doesn't apply: <code>sudo reboot</code></li>
</ul>
<h2>Step 5: Add a privileged (wheel group) user</h2>
<ul>
<li>In console/terminal: <code>sudo useradd -G wheel yourusername</code></li>
<li>Set password: <code>sudo passwd yourusername</code></li>
<li>Log out of root/default account</li>
<li>Log back in as your new named user</li>
</ul>
<h2>Step 6: Test networking as the named user</h2>
<ul>
<li>Login as your named user (<strong>not root</strong>)</li>
<li>Run:
<ul>
<li><code>ping -c1 google.com</code></li>
<li><code>ping -c1 ad01-yourname</code></li>
<li><code>ping -c1 fw01-yourname</code></li>
</ul>
</li>
</ul>
<p><em>(Deliverable 1 — screenshot all three successful pings in one shot)</em></p>
<h2>Step 7: Add DNS A + PTR records for dhcp01</h2>
<ul>
<li>On ad01: same procedure as [[lab2]] Steps 8 and 10
<ul>
<li>DNS Manager → Forward Lookup Zones → yourname.local → New Host (A or AAAA)</li>
<li>Name: <code>dhcp01-yourname</code></li>
<li>IP: <code>10.0.5.3</code></li>
<li>Check <strong>"Update associated pointer (PTR) record"</strong></li>
<li>Click <strong>Add Host</strong></li>
</ul>
</li>
</ul>
<h2>Step 8: Test DNS from wks01</h2>
<ul>
<li>On wks01, open PowerShell (same path as [[lab1]] Step 15)</li>
<li>Run: <code>ping dhcp01-yourname</code> (short hostname only, no domain suffix)</li>
</ul>
<p><em>(Deliverable 2 — screenshot successful ping using short hostname)</em></p>
<h2>Step 9: SSH into dhcp01 from wks01</h2>
<ul>
<li>In PowerShell on wks01: <code>ssh yourusername@dhcp01-yourname</code></li>
<li>Type <code>yes</code> if asked about host authenticity</li>
<li>Enter password when prompted</li>
</ul>
<p><em>(Deliverable 3 — screenshot successful SSH session as your named Linux user)</em></p>
<h2>Step 10: Basic navigation commands (run these on dhcp01, as your named user)</h2>
<ul>
<li><code>pwd</code> — show current directory</li>
<li><code>cd /home</code> then <code>ls</code> — go to /home and list contents</li>
<li><code>cd ..</code> — go up one directory (relative path)</li>
<li><code>ls -l</code> — long listing of files/directories</li>
<li><code>man hier</code> — read description of top-level Linux directories</li>
</ul>
<h2>Step 11: Try installing software without sudo (should fail)</h2>
<ul>
<li><code>mkdir sys255</code> then <code>cd sys255</code></li>
<li>Run: <code>yum install -y tree</code></li>
<li>Expected result: fails — "You need to be root to perform this command"</li>
</ul>
<h2>Step 12: Install software with sudo</h2>
<ul>
<li>Run: <code>sudo yum install -y tree</code></li>
<li>Enter your password when prompted</li>
</ul>
<h2>Step 13: Check your group membership</h2>
<ul>
<li>Run: <code>groups</code></li>
<li>Should show <code>wheel</code> listed (Linux equivalent of Windows Administrators group)</li>
</ul>
<h2>Step 14: Become root temporarily</h2>
<ul>
<li>Run: <code>sudo -i</code></li>
<li>Run: <code>whoami</code> (should show <code>root</code>)</li>
<li>Run: <code>pwd</code> (should show <code>/root</code>)</li>
<li>Run: <code>exit</code> to drop back to your normal user</li>
<li>Note: exiting a second time may close your SSH session entirely</li>
</ul>
<h2>Step 15: View command history</h2>
<ul>
<li>Run: <code>history</code></li>
<li>To see just the first 10: <code>history | head -n 10</code></li>
</ul>
<p><em>(Deliverable 4 — screenshot showing the first 10 commands in your history)</em></p>
<h2>Step 16: View hidden files</h2>
<ul>
<li>Go to home directory: <code>cd ~</code></li>
<li>Run: <code>ls</code> (normal listing)</li>
<li>Run: <code>ls -la</code> (shows hidden files — anything starting with <code>.</code>)</li>
</ul>
<h2>Step 17: View bash history file directly</h2>
<ul>
<li>Run: <code>cat .bash_history</code></li>
<li>If missing, log out of SSH and log back in first</li>
</ul>
<h2>Command Reference</h2>

Command | What it does
-- | --
sudo nmtui | Opens text-based network configuration tool
sudo systemctl restart NetworkManager | Restarts networking service to apply changes
sudo reboot | Restarts the system
sudo useradd -G wheel <user> | Creates a new user and adds them to the wheel (admin) group
sudo passwd <user> | Sets/changes a user's password
ping -c1 <host> | Sends a single ping to test connectivity
ssh <user>@<host> | Opens a remote shell session on another machine
pwd | Prints the current working directory
cd <path> | Changes directory (cd .. = up one level, cd ~ = home)
ls | Lists files/directories
ls -l | Long listing format (permissions, owner, size, date)
ls -la | Long listing including hidden files (starting with .)
man <command> | Opens the manual page for a command
mkdir <name> | Creates a new directory
yum install -y <package> | Installs a package (fails without root)
sudo yum install -y <package> | Installs a package with elevated privileges
groups | Shows which groups the current user belongs to
sudo -i | Starts an interactive root shell
whoami | Shows the currently logged-in user
exit | Leaves the current shell/session
history | Shows previously run commands
history \| head -n 10 | Shows only the first 10 commands from history
cat <file> | Prints a file's contents to the screen
ip a | Shows network interfaces and IP addresses (modern replacement for ifconfig)
df -h | Shows disk space usage in human-readable format
top | Shows real-time running processes and system resource usage


<h2>Observations</h2>
<h2>Issues / Troubleshooting</h2>
<h2>Conclusion</h2></body></html>