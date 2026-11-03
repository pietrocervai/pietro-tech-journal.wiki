# lab9
 
## Objective
 
Rehearse and complete the Linux assessment: build the replacement server **blog02** like any other host in the infrastructure (IP **.25**), join it to the `yourname.local` domain, install an HTTP server, then install and configure a blogging or content management system of your choice (**not WordPress**) and show it working — more than a "Hello world".
 
## About the assessment
 
- Your web server is gone — it has been replaced by a new server, **blog02**
- Properly rehearsed, the assessment should take about **30 minutes**
- ⚠️ web01 is decommissioned the morning of the assessment — practice on web01 or in your own virtual environment before then
- Open internet and open notes, but **not open e-neighbor** — you are on your own for the submission, with no communication with another student
## Requirements
 
- Normal setup like the other hosts in your infrastructure, with an IP of **.25**
- Join blog to your AD domain **after a snapshot**
- Log in to blog with PuTTY or PowerShell/ssh from a Windows system as a **domain user**
- Install and configure a content management system on blog
- Demonstrate your working blog via its URL
## Late penalties
 
| When the deliverables are handed in | Penalty |
|---|---|
| By the end of the assessment class | 0% |
| After class until 9:00 PM EST that day | -10% |
| 9:01 PM EST that day until 9:00 PM EST the next day | -25% |
| 9:01 PM EST until 9:00 PM EST the day after | -50% |
| After that | -100% |
 
## Pre-requisite
 
- fw02, ad02 and wks02 running — see [[assess1-fw|Assessment - fw02]], [[assess2-ad|Assessment - ad02]]
- A VM to practice on (web01 or your own) — web01 is already set up in [[lab7|Apache Lab]]
## Step 1: Snapshot the VM before changing anything
 
- Same as [[lab7|Apache Lab]] Step 1
## Step 2: Set the network adapter
 
- Same as [[lab7|Apache Lab]] Step 2 — bridge to your LAN
## Step 3: Network settings and hostname
 
- Same as [[lab7|Apache Lab]] Step 3 (`sudo nmtui`):
  - IPv4 **Manual**
  - Addresses: **10.0.5.25/24**
  - Gateway: **10.0.5.2**
  - DNS servers: **10.0.5.6**
  - Search domains: `yourname.local`
  - Hostname: `blog02-yourname`
- The assessment says the IP is `.25`, so `10.0.5.25`
- When rehearsing on web01, use `web01-yourname` and `10.0.5.10` wherever this lab says `blog02-yourname` and `10.0.5.25`
## Step 4: Create the named sudo user
 
- Same as [[lab7|Apache Lab]] Step 4
## Step 5: Add the DNS records, then test from Windows
 
### 5.1 Add the A + PTR records (on ad02)
 
- Same as [[lab7|Apache Lab]] Step 5 — name `blog02-yourname`, IP `10.0.5.25`
### 5.2 SSH in from a Windows system and run the checks
 
- From wks02 (PowerShell) or ad02 (PuTTY or PowerShell):
  - `ssh yourusername@blog02-yourname`
  - Log in as your **named local user** (not root)
- Elevate to root:
  - `sudo -i`
- Run the pings:
  - `ping -c1 google.com`
  - `ping -c1 ad02-yourname`
  - `ping -c1 fw02-yourname`
*(Deliverable 1 — screenshot of the SSH session from a Windows system to blog showing the login as a named user (not root), your elevation to root, and successful pings to google.com, ad02-name and fw02-name)*
 
### 5.3 Run the DNS lookups
 
- `nslookup` isn't installed by default on Rocky: `sudo dnf install -y bind-utils` — see [[lab7|Apache Lab]] Step 6
- In the same SSH session:
  - `nslookup 10.0.5.2`
  - `nslookup 10.0.5.6`
  - `nslookup champlain.edu`
- The first two should return the fw02 and ad02 names
- `champlain.edu` should return a "Non-authoritative answer" with an address
*(Deliverable 2 — screenshot of the SSH session from a Windows system to blog showing the nslookups for 10.0.5.2, 10.0.5.6 and champlain.edu)*
 
## Step 6: Take a snapshot, then join the domain
 
- The assessment says to join **after a snap** — take a Proxmox snapshot first (**Snapshots** tab → **Take Snapshot**), same as Step 1
- Follow [[lab7-domain-join|Tech Log - Linux Domain Join]] — time check, packages, `realm join`, `realm list`
- Confirm the server shows up under **Computers** in Active Directory Users and Computers on ad02
- Log out, then log in from a Windows system with your domain admin account:
  - PowerShell: `ssh firstname.lastname-adm@yourname.local@blog02-yourname`
  - PuTTY login as: `firstname.lastname-adm@yourname.local`
- ⚠️ Do this login before you use the `-adm` account anywhere else — the "Creating home directory" message only shows the first time
- Run `id`
*(Deliverable 3 — screenshot of the SSH session from a Windows system to blog showing the -adm AD account login after the domain join, its home directory creation, and the id command)*
 
## Step 7: Install the HTTP server
 
- After joining the domain, follow [[lab7-apache|Tech Log - Apache and firewall-cmd]] Steps 1–3:
  - Install httpd
  - Open the firewall with `--permanent`, then reload
  - Enable and start httpd
- Confirm you can reach the default page by hostname from wks02
## Step 8: Install the blog (MediaWiki)
 
- This uses **MediaWiki**, the software shown in the PDF's screenshot — any CMS except WordPress is allowed
- If you pick a different one, the AD login, PHP, database and firewall parts still apply, but the download and installer steps will differ
- MediaWiki 1.43 LTS (1.43.9 at the time of writing) needs **PHP 8.1 or newer**, and Rocky 9's default PHP is 8.0 — so you switch PHP version first
- Note: "Blog w/ AD account" in the PDF could mean installing while logged in with your domain account, or logging in to the blog with your AD account — confirm with your instructor. This step covers the first meaning
### 8.1 Log in with your AD account and give it sudo
 
- Domain accounts have no sudo rights by default, so give the Domain Admins group sudo from a **local** sudo user:
  - `sudo visudo -f /etc/sudoers.d/domain-admins`
  - Press `i` and add this line:
```
%domain\ admins@yourname.local ALL=(ALL) ALL
```
  - Press `Esc`, then `:wq` to save
- The group name has to match what `id` prints for your domain account, with the space escaped by a backslash
- Log out, then log in with your domain admin account:
  - PuTTY login as: `firstname.lastname-adm@yourname.local`
  - PowerShell: `ssh firstname.lastname-adm@yourname.local@blog02-yourname`
- Check it worked:
  - `id`
  - `sudo -l`
- Do the rest of this step (and Step 7 if you haven't yet) with this account
### 8.2 Switch PHP to a version MediaWiki supports
 
- `php -v` — see what you have now
- `sudo dnf module list php` — see which streams are available
- `sudo dnf module switch-to php:8.2 -y`
- If 8.2 isn't listed, use the newest stream that is 8.1 or higher (up to 8.3)
- `php -v` — confirm it now shows 8.1 or higher
- The newest stable MediaWiki (1.46) needs PHP 8.3 or higher — use the 8.3 stream if you pick that one
### 8.3 Install the PHP extensions
 
- Required:
  - `sudo dnf install -y php-mysqlnd php-xml php-mbstring php-intl`
- Optional (the installer recommends them):
  - `sudo dnf install -y php-gd php-opcache php-pecl-apcu`
- Restart so Apache loads them:
  - `sudo systemctl restart httpd`
- If `php-fpm` is installed on your server, restart it too:
  - `sudo systemctl restart php-fpm`
### 8.4 Install and start MariaDB
 
- `sudo dnf install -y mariadb-server`
- `sudo systemctl enable --now mariadb`
- `systemctl status mariadb` — confirm "active (running)"
- Tidy up the default settings:
  - `sudo mysql_secure_installation`
  - Enter for the current root password (there isn't one yet)
  - Set a root password when asked, and write it down
  - Answer **Y** to removing anonymous users, disallowing remote root login, removing the test database, and reloading the privilege tables
  - The exact prompts differ a little between versions
### 8.5 Create the wiki database and user
 
- Open the MariaDB prompt: `sudo mysql -u root -p` (or just `sudo mysql` if you didn't set a root password)
- Run these one at a time, with your own password instead of `StrongPasswordHere`:
```
CREATE DATABASE my_wiki;
CREATE USER 'wikiuser'@'localhost' IDENTIFIED BY 'StrongPasswordHere';
GRANT ALL PRIVILEGES ON my_wiki.* TO 'wikiuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
- Write down the database name, user and password — the installer asks for them
### 8.6 Download MediaWiki
 
- `cd /tmp`
- `curl -LO https://releases.wikimedia.org/mediawiki/1.43/mediawiki-1.43.9.tar.gz`
- If the version has moved on, copy the current link from https://www.mediawiki.org/wiki/Download — choose the LTS or the stable release
- `ls -lh mediawiki-*.tar.gz` — confirm the file downloaded
### 8.7 Extract it into the web root
 
- `sudo mkdir /var/www/html/blog`
- `sudo tar -xzf /tmp/mediawiki-1.43.9.tar.gz -C /var/www/html/blog --strip-components=1`
- `ls /var/www/html/blog` — you should see `index.php`, `includes` and `mw-config`
- Using a subfolder keeps it away from the `index.html` and `index.php` you made in the Apache lab — the site will live at `/blog/`
- Give Apache ownership:
  - `sudo chown -R apache:apache /var/www/html/blog`
- `sudo systemctl restart httpd`
### 8.8 Open the web installer
 
- On wks02, browser → `http://blog02-yourname/blog/`
- It should redirect to the MediaWiki installer
- If you get a blank page or an error: `sudo tail -n 20 /var/log/httpd/error_log`
### 8.9 Walk through the installer
 
- **Language:** pick your language → **Continue**
- **Environment check:** it should say "The environment has been checked. You can install MediaWiki." → **Continue**
  - If it lists a missing PHP extension, go back to 8.3 and install it
- **Connect to database:**
  - Database type: **MariaDB, MySQL, or compatible**
  - Database host: `localhost`
  - Database name: `my_wiki`
  - Database table prefix: leave empty
  - Database username: `wikiuser`
  - Database password: the one from 8.5
  - → **Continue**
- **Database settings:** keep the defaults → **Continue**
- **Name:**
  - Name of wiki: for example `blog02-yourname`
  - Administrator account: choose a username and a password, and add an email
  - Choose **Ask me more questions** to see the options page
  - → **Continue**
- **Options:** the defaults are fine; for who can edit, pick the option you want (for example "authorized editors only") → **Continue**
- **Install:** → **Continue** and wait until it finishes
- On the last page, click **Download LocalSettings.php**
### 8.10 Put LocalSettings.php on the server
 
- On wks02, in PowerShell:
```
scp $HOME\Downloads\LocalSettings.php yourusername@blog02-yourname:/tmp/
```
- `yourusername` is your local Linux user
- On the server:
  - `sudo mv /tmp/LocalSettings.php /var/www/html/blog/`
  - `sudo chown apache:apache /var/www/html/blog/LocalSettings.php`
  - `sudo restorecon -v /var/www/html/blog/LocalSettings.php`
- The `restorecon` fixes the SELinux label — a file moved from another folder keeps its old label and Apache is refused when it tries to read it
### 8.11 Check the blog is running
 
- Browser on wks02 → `http://blog02-yourname/blog/`
- You should see the MediaWiki main page instead of the installer
- If something is wrong:
  - Error page or blank page → `sudo tail -n 20 /var/log/httpd/error_log`
  - Can't connect to the database → check the name, user and password from 8.5; if it still fails, run `sudo setsebool -P httpd_can_network_connect_db 1` and restart httpd
  - Installer shows up again → `LocalSettings.php` is missing or in the wrong folder
  - Permission denied on `LocalSettings.php` → run the `restorecon` from 8.10 again
## Step 9: Show it working
 
- The blog must show **more than a "Hello world"** page
- Log in (top right) with the administrator account from 8.9
- Edit the main page:
  - Click **Edit**, replace the default text with a short welcome and a few sections
  - Click **Save changes**
- Create more pages:
  - In the address bar: `http://blog02-yourname/blog/index.php?title=About`
  - Click **Create**, add text, and save
  - Do it again for two or three more pages or posts
### 9.1 Create the blog entry the assessment asks for
 
- Create a page, for example `http://blog02-yourname/blog/index.php?title=Blog_Entry`
- It must have **your full name** prominently displayed, as a big heading at the top
- It must include the **original URL** of the blog software you chose (for MediaWiki: https://www.mediawiki.org)
- Wiki text you can use:
```
= Your Full Name =
This blog runs on MediaWiki.
Original site: https://www.mediawiki.org
== A heading ==
* a bullet
[[About]] makes a link to another page.
[[Category:Assessment]]
```
- Link the entry from the main page
- Open **Recent changes** to show all your edits
### 9.2 Optional: add a meme
 
- Allow uploads:
  - `sudo vi /var/www/html/blog/LocalSettings.php`
  - Find `$wgEnableUploads = false;` and change it to `true`
- Let Apache write to the images folder, with the right SELinux label:
  - `sudo chown -R apache:apache /var/www/html/blog/images`
  - `sudo dnf install -y policycoreutils-python-utils`
  - `sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/blog/images(/.*)?"`
  - `sudo restorecon -Rv /var/www/html/blog/images`
- On the wiki, open **Upload file** from the left menu and upload your meme
- Add it to your entry: `[[File:YourMeme.jpg|thumb|a caption]]`
- If the upload fails: `sudo tail -n 20 /var/log/httpd/error_log`
### 9.3 Browse it from wks02 with your AD account
 
- Log in to wks02 as your domain admin: `firstname.lastname-adm@yourname`
- Open Chrome and go to `http://blog02-yourname/blog/` — **by hostname**, not the IP
- Show the blog home page with your entry on it
*(Deliverable 4 — screenshot of a browsing session from wks02 using your -adm AD account to your blog's home page, browsed by hostname, with a blog entry showing your name prominently and the original URL of the blog software; a meme is always appreciated)*
 
## Step 10: Time yourself
 
- Run the whole thing from a clean snapshot and time each block
- Target: about 30 minutes in total
- Write down what took longest — that's the part to rehearse again
## Checklist before the assessment
 
- Server named `blog02-yourname` with IP `10.0.5.25`
- A and PTR records exist for it on ad02
- SSH session as a named user, root elevation, pings and nslookups ready for Deliverables 1 and 2
- Snapshot taken, then domain joined — shows in Active Directory
- `-adm` account login with the home directory creation and `id` ready for Deliverable 3
- httpd installed, running, enabled, and allowed through the firewall
- Blog software installed (not WordPress) and set up
- Real content showing, not just "Hello world"
- A blog entry with your name prominently displayed and the original URL of the software
- Reachable from wks02 by hostname, logged in with your `-adm` account
- Your install notes written down
