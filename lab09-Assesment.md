# lab9
 
## Objective
 
Rehearse the Linux assessment: build a new Linux server like any other host in the infrastructure, join it to the `yourname.local` domain, install an HTTP server, then install and set up a blogging or content management system of your choice (**not WordPress**) and show it working — more than a "Hello world".
 
## About the assessment
 
- Next week web02 is gone and replaced by a server called **blog**
- Properly rehearsed, the assessment should take about **30 minutes**
- ⚠️ web01 is decommissioned the morning of the assessment — practice on web01 or in your own virtual environment before then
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
  - Addresses: the IP for this server (see note below)
  - Gateway: **10.0.5.2**
  - DNS servers: **10.0.5.6**
  - Search domains: `yourname.local`
  - Hostname: `blog01-yourname` (use the name the assessment gives you)
- The PDF only says the IP is "under .11" — confirm with your instructor whether that means `.11` or a lower address
- In your lab, `10.0.5.2`, `.4`, `.6`, `.8` and `.10` are already used — pick one that isn't
## Step 4: Create the named sudo user
 
- Same as [[lab7|Apache Lab]] Step 4
## Step 5: Add the DNS A + PTR records (on ad02)
 
- Same as [[lab7|Apache Lab]] Step 5 — name and IP of the new server
## Step 6: Join the domain
 
- Follow [[lab7-domain-join|Tech Log - Linux Domain Join]] — time check, packages, `realm join`, `realm list`
- Confirm the server shows up under **Computers** in Active Directory Users and Computers on ad02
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
  - PowerShell: `ssh firstname.lastname-adm@yourname.local@blog01-yourname`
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
 
- On wks02, browser → `http://blog01-yourname/blog/`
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
  - Name of wiki: for example `blog01-yourname`
  - Administrator account: choose a username and a password, and add an email
  - Choose **Ask me more questions** to see the options page
  - → **Continue**
- **Options:** the defaults are fine; for who can edit, pick the option you want (for example "authorized editors only") → **Continue**
- **Install:** → **Continue** and wait until it finishes
- On the last page, click **Download LocalSettings.php**
### 8.10 Put LocalSettings.php on the server
 
- On wks02, in PowerShell:
```
scp $HOME\Downloads\LocalSettings.php yourusername@blog01-yourname:/tmp/
```
- `yourusername` is your local Linux user
- On the server:
  - `sudo mv /tmp/LocalSettings.php /var/www/html/blog/`
  - `sudo chown apache:apache /var/www/html/blog/LocalSettings.php`
  - `sudo restorecon -v /var/www/html/blog/LocalSettings.php`
- The `restorecon` fixes the SELinux label — a file moved from another folder keeps its old label and Apache is refused when it tries to read it
### 8.11 Check the blog is running
 
- Browser on wks02 → `http://blog01-yourname/blog/`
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
  - In the address bar: `http://blog01-yourname/blog/index.php?title=About`
  - Click **Create**, add text, and save
  - Do it again for two or three more pages or posts
- Wiki text you can use in a page:
```
== A heading ==
Some normal text.
* a bullet
* another bullet
[[About]] makes a link to another page.
[[Category:Rehearsal]]
```
- Link the pages together from the main page
- Open **Recent changes** to show all your edits
- Browse the finished site from wks02 by hostname, logged out, to show the public pages
- Screenshot the public pages, the login, and the content
## Step 10: Time yourself
 
- Run the whole thing from a clean snapshot and time each block
- Target: about 30 minutes in total
- Write down what took longest — that's the part to rehearse again
## Checklist before the assessment
 
- Server named and addressed like the rest of the infrastructure
- A and PTR records exist for it on ad02
- Domain joined, shows in Active Directory
- httpd installed, running, enabled, and allowed through the firewall
- Blog software installed (not WordPress) and set up
- Real content showing, not just "Hello world"
- Reachable from wks02 by hostname
- Your install notes written down

 