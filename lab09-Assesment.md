<html><head></head><body><h1>lab9</h1>
<h2>Objective</h2>
<p>Rehearse and complete the Linux assessment: build the replacement server <strong>blog02</strong> like any other host in the infrastructure (IP <strong>.25</strong>), join it to the <code>yourname.local</code> domain, install an HTTP server, then install and configure a blogging or content management system of your choice (<strong>not WordPress</strong>) and show it working — more than a "Hello world".</p>
<h2>About the assessment</h2>
<ul>
<li>Your web server is gone — it has been replaced by a new server, <strong>blog02</strong></li>
<li>Properly rehearsed, the assessment should take about <strong>30 minutes</strong></li>
<li>⚠️ web01 is decommissioned the morning of the assessment — practice on web01 or in your own virtual environment before then</li>
<li>Open internet and open notes, but <strong>not open e-neighbor</strong> — you are on your own for the submission, with no communication with another student</li>
</ul>
<h2>Requirements</h2>
<ul>
<li>Normal setup like the other hosts in your infrastructure, with an IP of <strong>.25</strong></li>
<li>Join blog to your AD domain <strong>after a snapshot</strong></li>
<li>Log in to blog with PuTTY or PowerShell/ssh from a Windows system as a <strong>domain user</strong></li>
<li>Install and configure a content management system on blog</li>
<li>Demonstrate your working blog via its URL</li>
</ul>
<h2>Late penalties</h2>

When the deliverables are handed in | Penalty
-- | --
By the end of the assessment class | 0%
After class until 9:00 PM EST that day | -10%
9:01 PM EST that day until 9:00 PM EST the next day | -25%
9:01 PM EST until 9:00 PM EST the day after | -50%
After that | -100%


<h2>Pre-requisite</h2>
<ul>
<li>fw02, ad02 and wks02 running — see [[assess1-fw|Assessment - fw02]], [[assess2-ad|Assessment - ad02]]</li>
<li>A VM to practice on (web01 or your own) — web01 is already set up in [[lab7|Apache Lab]]</li>
</ul>
<h2>Step 1: Snapshot the VM before changing anything</h2>
<ul>
<li>Same as [[lab7|Apache Lab]] Step 1</li>
</ul>
<h2>Step 2: Set the network adapter</h2>
<ul>
<li>Same as [[lab7|Apache Lab]] Step 2 — bridge to your LAN</li>
</ul>
<h2>Step 3: Network settings and hostname</h2>
<ul>
<li>Same as [[lab7|Apache Lab]] Step 3 (<code>sudo nmtui</code>):
<ul>
<li>IPv4 <strong>Manual</strong></li>
<li>Addresses: <strong>10.0.5.25/24</strong></li>
<li>Gateway: <strong>10.0.5.2</strong></li>
<li>DNS servers: <strong>10.0.5.6</strong></li>
<li>Search domains: <code>yourname.local</code></li>
<li>Hostname: <code>blog02-yourname</code></li>
</ul>
</li>
<li>The assessment says the IP is <code>.25</code>, so <code>10.0.5.25</code></li>
<li>When rehearsing on web01, use <code>web01-yourname</code> and <code>10.0.5.10</code> wherever this lab says <code>blog02-yourname</code> and <code>10.0.5.25</code></li>
</ul>
<h2>Step 4: Create the named sudo user</h2>
<ul>
<li>Same as [[lab7|Apache Lab]] Step 4</li>
</ul>
<h2>Step 5: Add the DNS records, then test from Windows</h2>
<h3>5.1 Add the A + PTR records (on ad02)</h3>
<ul>
<li>Same as [[lab7|Apache Lab]] Step 5 — name <code>blog02-yourname</code>, IP <code>10.0.5.25</code></li>
</ul>
<h3>5.2 SSH in from a Windows system and run the checks</h3>
<ul>
<li>From wks02 (PowerShell) or ad02 (PuTTY or PowerShell):
<ul>
<li><code>ssh yourusername@blog02-yourname</code></li>
<li>Log in as your <strong>named local user</strong> (not root)</li>
</ul>
</li>
<li>Elevate to root:
<ul>
<li><code>sudo -i</code></li>
</ul>
</li>
<li>Run the pings:
<ul>
<li><code>ping -c1 google.com</code></li>
<li><code>ping -c1 ad02-yourname</code></li>
<li><code>ping -c1 fw02-yourname</code></li>
</ul>
</li>
</ul>
<p><em>(Deliverable 1 — screenshot of the SSH session from a Windows system to blog showing the login as a named user (not root), your elevation to root, and successful pings to google.com, ad02-name and fw02-name)</em></p>
<h3>5.3 Run the DNS lookups</h3>
<ul>
<li><code>nslookup</code> isn't installed by default on Rocky: <code>sudo dnf install -y bind-utils</code> — see [[lab7|Apache Lab]] Step 6</li>
<li>In the same SSH session:
<ul>
<li><code>nslookup 10.0.5.2</code></li>
<li><code>nslookup 10.0.5.6</code></li>
<li><code>nslookup champlain.edu</code></li>
</ul>
</li>
<li>The first two should return the fw02 and ad02 names</li>
<li><code>champlain.edu</code> should return a "Non-authoritative answer" with an address</li>
</ul>
<p><em>(Deliverable 2 — screenshot of the SSH session from a Windows system to blog showing the nslookups for 10.0.5.2, 10.0.5.6 and champlain.edu)</em></p>
<h2>Step 6: Take a snapshot, then join the domain</h2>
<ul>
<li>The assessment says to join <strong>after a snap</strong> — take a Proxmox snapshot first (<strong>Snapshots</strong> tab → <strong>Take Snapshot</strong>), same as Step 1</li>
<li>Follow [[lab7-domain-join|Tech Log - Linux Domain Join]] — time check, packages, <code>realm join</code>, <code>realm list</code></li>
<li>Confirm the server shows up under <strong>Computers</strong> in Active Directory Users and Computers on ad02</li>
<li>Log out, then log in from a Windows system with your domain admin account:
<ul>
<li>PowerShell: <code>ssh firstname.lastname-adm@yourname.local@blog02-yourname</code></li>
<li>PuTTY login as: <code>firstname.lastname-adm@yourname.local</code></li>
</ul>
</li>
<li>⚠️ Do this login before you use the <code>-adm</code> account anywhere else — the "Creating home directory" message only shows the first time</li>
<li>Run <code>id</code></li>
</ul>
<p><em>(Deliverable 3 — screenshot of the SSH session from a Windows system to blog showing the -adm AD account login after the domain join, its home directory creation, and the id command)</em></p>
<h3>6.1 Give Domain Admins sudo (as your local sudo user)</h3>
<ul>
<li>Domain accounts have no sudo rights by default, so set this up before you use the <code>-adm</code> account for installs</li>
<li>Log in as your <strong>local</strong> sudo user: <code>ssh yourusername@blog02-yourname</code></li>
<li>Check the exact group name your domain admin account gets:
<ul>
<li><code>id firstname.lastname-adm@yourname.local</code></li>
<li>Look for <code>domain admins@yourname.local</code> in the groups list</li>
</ul>
</li>
<li>Open the sudoers file for the group:
<ul>
<li><code>sudo visudo -f /etc/sudoers.d/domain-admins</code></li>
<li>Press <code>i</code> and add this line, with a backslash before the space:</li>
</ul>
</li>
</ul>
<pre><code>%domain\ admins@yourname.local ALL=(ALL) ALL
</code></pre>
<ul>
<li>Press <code>Esc</code>, then <code>:wq</code> to save</li>
<li>Check the file for mistakes: <code>sudo visudo -c</code></li>
<li>Log out, log in as <code>firstname.lastname-adm@yourname.local</code>, and run <code>sudo -l</code></li>
<li>It should list <code>(ALL) ALL</code> after you type the password</li>
</ul>
<h2>Step 7: Install the HTTP server</h2>
<ul>
<li>Do this as your <code>-adm</code> account once Step 6.1 is done, or as your local sudo user</li>
<li>After joining the domain, follow [[lab7-apache|Tech Log - Apache and firewall-cmd]] Steps 1–3:
<ul>
<li>Install httpd</li>
<li>Open the firewall with <code>--permanent</code>, then reload</li>
<li>Enable and start httpd</li>
</ul>
</li>
<li>Confirm you can reach the default page by hostname from wks02</li>
</ul>
<h2>Step 8: Install the blog (MediaWiki)</h2>
<ul>
<li>This uses <strong>MediaWiki</strong>, the software shown in the PDF's screenshot — any CMS except WordPress is allowed</li>
<li>If you pick a different one, the AD login, PHP, database and firewall parts still apply, but the download and installer steps will differ</li>
<li>MediaWiki 1.43 LTS (1.43.9 at the time of writing) needs <strong>PHP 8.1 or newer</strong>, and Rocky 9's default PHP is 8.0 — so you switch PHP version first</li>
<li>Note: "Blog w/ AD account" in the PDF could mean installing while logged in with your domain account, or logging in to the blog with your AD account — confirm with your instructor. This step covers the first meaning</li>
</ul>
<h3>8.1 Confirm your AD account has sudo</h3>
<ul>
<li>The sudo rule for Domain Admins was set up in Step 6.1</li>
<li>Log in as your domain admin account:
<ul>
<li>PuTTY login as: <code>firstname.lastname-adm@yourname.local</code></li>
<li>PowerShell: <code>ssh firstname.lastname-adm@yourname.local@blog02-yourname</code></li>
</ul>
</li>
<li><code>sudo -l</code> — it should list <code>(ALL) ALL</code></li>
<li>Do the rest of this step with this account</li>
</ul>
<h3>8.2 Pick a PHP version MediaWiki supports</h3>
<ul>
<li><code>php -v</code> — on a fresh server this says "command not found" because PHP isn't installed yet; that's fine</li>
<li><code>sudo dnf module list php</code> — see which streams are available</li>
<li>Fresh server (no PHP yet):
<ul>
<li><code>sudo dnf module enable php:8.2 -y</code></li>
</ul>
</li>
<li>If PHP is already installed (like on web01):
<ul>
<li><code>sudo dnf module switch-to php:8.2 -y</code></li>
</ul>
</li>
<li>If 8.2 isn't listed, use the newest stream that is 8.1 or higher (up to 8.3)</li>
<li>The newest stable MediaWiki (1.46) needs PHP 8.3 or higher — use the 8.3 stream if you pick that one</li>
</ul>
<h3>8.3 Install PHP and the extensions</h3>
<ul>
<li>Install PHP itself with the required extensions:
<ul>
<li><code>sudo dnf install -y php php-mysqlnd php-xml php-mbstring php-intl</code></li>
</ul>
</li>
<li>Optional (the installer recommends them):
<ul>
<li><code>sudo dnf install -y php-gd php-opcache php-pecl-apcu</code></li>
</ul>
</li>
<li><code>php -v</code> — confirm it now shows 8.1 or higher</li>
<li>Restart so Apache loads PHP:
<ul>
<li><code>sudo systemctl restart httpd</code></li>
</ul>
</li>
<li>If <code>php-fpm</code> is installed on your server, restart it too:
<ul>
<li><code>sudo systemctl restart php-fpm</code></li>
</ul>
</li>
</ul>
<h3>8.4 Install and start MariaDB</h3>
<ul>
<li><code>sudo dnf install -y mariadb-server</code></li>
<li><code>sudo systemctl enable --now mariadb</code></li>
<li><code>systemctl status mariadb</code> — confirm "active (running)"</li>
<li>Tidy up the default settings:
<ul>
<li><code>sudo mysql_secure_installation</code></li>
<li>Enter for the current root password (there isn't one yet)</li>
<li>Set a root password when asked, and write it down</li>
<li>Answer <strong>Y</strong> to removing anonymous users, disallowing remote root login, removing the test database, and reloading the privilege tables</li>
<li>The exact prompts differ a little between versions</li>
</ul>
</li>
</ul>
<h3>8.5 Create the wiki database and user</h3>
<ul>
<li>Open the MariaDB prompt: <code>sudo mysql -u root -p</code> (or just <code>sudo mysql</code> if you didn't set a root password)</li>
<li>Run these one at a time, with your own password instead of <code>StrongPasswordHere</code>:</li>
</ul>
<pre><code>CREATE DATABASE my_wiki;
CREATE USER 'wikiuser'@'localhost' IDENTIFIED BY 'StrongPasswordHere';
GRANT ALL PRIVILEGES ON my_wiki.* TO 'wikiuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
</code></pre>
<ul>
<li>Write down the database name, user and password — the installer asks for them</li>
</ul>
<h3>8.6 Download MediaWiki</h3>
<ul>
<li><code>cd /tmp</code></li>
<li><code>curl -LO https://releases.wikimedia.org/mediawiki/1.43/mediawiki-1.43.9.tar.gz</code></li>
<li>If the version has moved on, copy the current link from https://www.mediawiki.org/wiki/Download — choose the LTS or the stable release</li>
<li><code>ls -lh mediawiki-*.tar.gz</code> — confirm the file downloaded</li>
</ul>
<h3>8.7 Extract it into the web root</h3>
<ul>
<li><code>sudo mkdir /var/www/html/blog</code></li>
<li><code>sudo tar -xzf /tmp/mediawiki-1.43.9.tar.gz -C /var/www/html/blog --strip-components=1</code></li>
<li><code>ls /var/www/html/blog</code> — you should see <code>index.php</code>, <code>includes</code> and <code>mw-config</code></li>
<li>Using a subfolder keeps it away from the <code>index.html</code> and <code>index.php</code> you made in the Apache lab — the site will live at <code>/blog/</code></li>
<li>Give Apache ownership:
<ul>
<li><code>sudo chown -R apache:apache /var/www/html/blog</code></li>
</ul>
</li>
<li><code>sudo systemctl restart httpd</code></li>
</ul>
<h3>8.8 Open the web installer</h3>
<ul>
<li>On wks02, browser → <code>http://blog02-yourname/blog/</code></li>
<li>It should redirect to the MediaWiki installer</li>
<li>If you get a blank page or an error: <code>sudo tail -n 20 /var/log/httpd/error_log</code></li>
</ul>
<h3>8.9 Walk through the installer</h3>
<ul>
<li><strong>Language:</strong> pick your language → <strong>Continue</strong></li>
<li><strong>Environment check:</strong> it should say "The environment has been checked. You can install MediaWiki." → <strong>Continue</strong>
<ul>
<li>If it lists a missing PHP extension, go back to 8.3 and install it</li>
</ul>
</li>
<li><strong>Connect to database:</strong>
<ul>
<li>Database type: <strong>MariaDB, MySQL, or compatible</strong></li>
<li>Database host: <code>localhost</code></li>
<li>Database name: <code>my_wiki</code></li>
<li>Database table prefix: leave empty</li>
<li>Database username: <code>wikiuser</code></li>
<li>Database password: the one from 8.5</li>
<li>→ <strong>Continue</strong></li>
</ul>
</li>
<li><strong>Database settings:</strong> keep the defaults → <strong>Continue</strong></li>
<li><strong>Name:</strong>
<ul>
<li>Name of wiki: for example <code>blog02-yourname</code></li>
<li>Administrator account: choose a username and a password, and add an email</li>
<li>Choose <strong>Ask me more questions</strong> to see the options page</li>
<li>→ <strong>Continue</strong></li>
</ul>
</li>
<li><strong>Options:</strong> the defaults are fine; for who can edit, pick the option you want (for example "authorized editors only") → <strong>Continue</strong></li>
<li><strong>Install:</strong> → <strong>Continue</strong> and wait until it finishes</li>
<li>On the last page, click <strong>Download LocalSettings.php</strong></li>
</ul>
<h3>8.10 Put LocalSettings.php on the server</h3>
<ul>
<li>On wks02, in PowerShell:</li>
</ul>
<pre><code>scp $HOME\Downloads\LocalSettings.php yourusername@blog02-yourname:/tmp/
</code></pre>
<ul>
<li><code>yourusername</code> is your local Linux user</li>
<li>On the server:
<ul>
<li><code>sudo mv /tmp/LocalSettings.php /var/www/html/blog/</code></li>
<li><code>sudo chown apache:apache /var/www/html/blog/LocalSettings.php</code></li>
<li><code>sudo restorecon -v /var/www/html/blog/LocalSettings.php</code></li>
</ul>
</li>
<li>The <code>restorecon</code> fixes the SELinux label — a file moved from another folder keeps its old label and Apache is refused when it tries to read it</li>
</ul>
<h3>8.11 Check the blog is running</h3>
<ul>
<li>Browser on wks02 → <code>http://blog02-yourname/blog/</code></li>
<li>You should see the MediaWiki main page instead of the installer</li>
<li>If something is wrong:
<ul>
<li>Error page or blank page → <code>sudo tail -n 20 /var/log/httpd/error_log</code></li>
<li>Can't connect to the database → check the name, user and password from 8.5; if it still fails, run <code>sudo setsebool -P httpd_can_network_connect_db 1</code> and restart httpd</li>
<li>Installer shows up again → <code>LocalSettings.php</code> is missing or in the wrong folder</li>
<li>Permission denied on <code>LocalSettings.php</code> → run the <code>restorecon</code> from 8.10 again</li>
</ul>
</li>
</ul>
<h2>Step 9: Show it working</h2>
<ul>
<li>The blog must show <strong>more than a "Hello world"</strong> page</li>
<li>Log in (top right) with the administrator account from 8.9</li>
<li>Edit the main page:
<ul>
<li>Click <strong>Edit</strong>, replace the default text with a short welcome and a few sections</li>
<li>Click <strong>Save changes</strong></li>
</ul>
</li>
<li>Create more pages:
<ul>
<li>In the address bar: <code>http://blog02-yourname/blog/index.php?title=About</code></li>
<li>Click <strong>Create</strong>, add text, and save</li>
<li>Do it again for two or three more pages or posts</li>
</ul>
</li>
</ul>
<h3>9.1 Create the blog entry the assessment asks for</h3>
<ul>
<li>Create a page, for example <code>http://blog02-yourname/blog/index.php?title=Blog_Entry</code></li>
<li>It must have <strong>your full name</strong> prominently displayed, as a big heading at the top</li>
<li>It must include the <strong>original URL</strong> of the blog software you chose (for MediaWiki: https://www.mediawiki.org)</li>
<li>Wiki text you can use:</li>
</ul>
<pre><code>= Your Full Name =
This blog runs on MediaWiki.
Original site: https://www.mediawiki.org
== A heading ==
* a bullet
[[About]] makes a link to another page.
[[Category:Assessment]]
</code></pre>
<ul>
<li>Link the entry from the main page</li>
<li>Open <strong>Recent changes</strong> to show all your edits</li>
</ul>
<h3>9.2 Optional: add a meme</h3>
<ul>
<li>Allow uploads:
<ul>
<li><code>sudo vi /var/www/html/blog/LocalSettings.php</code></li>
<li>Find <code>$wgEnableUploads = false;</code> and change it to <code>true</code></li>
</ul>
</li>
<li>Let Apache write to the images folder, with the right SELinux label:
<ul>
<li><code>sudo chown -R apache:apache /var/www/html/blog/images</code></li>
<li><code>sudo dnf install -y policycoreutils-python-utils</code></li>
<li><code>sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/blog/images(/.*)?"</code></li>
<li><code>sudo restorecon -Rv /var/www/html/blog/images</code></li>
</ul>
</li>
<li>On the wiki, open <strong>Upload file</strong> from the left menu and upload your meme</li>
<li>Add it to your entry: <code>[[File:YourMeme.jpg|thumb|a caption]]</code></li>
<li>If the upload fails: <code>sudo tail -n 20 /var/log/httpd/error_log</code></li>
</ul>
<h3>9.3 Browse it from wks02 with your AD account</h3>
<ul>
<li>Log in to wks02 as your domain admin: <code>firstname.lastname-adm@yourname</code></li>
<li>Open Chrome and go to <code>http://blog02-yourname/blog/</code> — <strong>by hostname</strong>, not the IP</li>
<li>Show the blog home page with your entry on it</li>
</ul>
<p><em>(Deliverable 4 — screenshot of a browsing session from wks02 using your -adm AD account to your blog's home page, browsed by hostname, with a blog entry showing your name prominently and the original URL of the blog software; a meme is always appreciated)</em></p>
<h2>Step 10: Time yourself</h2>
<ul>
<li>Run the whole thing from a clean snapshot and time each block</li>
<li>Target: about 30 minutes in total</li>
<li>Write down what took longest — that's the part to rehearse again</li>
</ul>
<h2>Checklist before the assessment</h2>
<ul>
<li>Server named <code>blog02-yourname</code> with IP <code>10.0.5.25</code></li>
<li>A and PTR records exist for it on ad02</li>
<li>SSH session as a named user, root elevation, pings and nslookups ready for Deliverables 1 and 2</li>
<li>Snapshot taken, then domain joined — shows in Active Directory</li>
<li><code>-adm</code> account login with the home directory creation and <code>id</code> ready for Deliverable 3</li>
<li>httpd installed, running, enabled, and allowed through the firewall</li>
<li>Blog software installed (not WordPress) and set up</li>
<li>Real content showing, not just "Hello world"</li>
<li>A blog entry with your name prominently displayed and the original URL of the software</li>
<li>Reachable from wks02 by hostname, logged in with your <code>-adm</code> account</li>
<li>Your install notes written down</li>
</ul>
<h2>Observations</h2>
<h2>Issues / Troubleshooting</h2>
<h2>Conclusion</h2></body></html>