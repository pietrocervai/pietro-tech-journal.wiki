# lab7-apache
 
## Objective
 
Install Apache (httpd) on web01, open the firewall for web traffic with firewall-cmd, replace the default page with my own, and add PHP.
 
## Pre-requisite
 
- web01 set up with a named sudo user and a DNS A record — see [[lab7|Apache Lab]] Steps 1–6
- DNS record steps — see [[lab2|Lab 02 - DNS - ADDS Role]] Steps 8 and 10
## Step 1: Install Apache
 
- On web01: `sudo dnf install -y httpd`
## Step 2: Open the firewall for web traffic
 
- Pick **one method** — services (easier) or ports. Either way, open **both** HTTP (port 80) and HTTPS (port 443):
  - `sudo firewall-cmd --add-service=http --permanent`
  - `sudo firewall-cmd --add-service=https --permanent`
  - OR: `sudo firewall-cmd --add-port=80/tcp --permanent` and `sudo firewall-cmd --add-port=443/tcp --permanent`
- `sudo firewall-cmd --reload`
- `sudo firewall-cmd --list-all`
- Confirm `http` and `https` appear under services (or `80/tcp 443/tcp` under ports)
- ⚠️ Don't forget `--permanent` and `--reload`
## Step 3: Enable and start httpd
 
- `sudo systemctl enable httpd`
- `sudo systemctl start httpd`
- `sudo systemctl status httpd` — confirm "active (running)"
- ⚠️ Forgetting `enable` means Apache won't come back after a reboot
## Step 4: Browse to web01 from wks02
 
- On wks02: open a browser → go to `http://web01-yourname`
- You should see the default Apache test page
- Scroll down and read the message to administrators — it names the file to delete
## Step 5: Remove the welcome page and add my own
 
- On web01: `sudo -i`
- `rm /etc/httpd/conf.d/welcome.conf`
- `systemctl restart httpd`
- `cd /var/www/html`
- `echo "<h1>Welcome to web01-yourname</h1>" > index.html`
- `cat index.html` to confirm
- On wks02, refresh `http://web01-yourname` — my message shows
## Step 6: Install PHP
 
- `dnf install -y php`
- Restart Apache so it loads PHP: `systemctl restart httpd`
## Step 7: Create a PHP page
 
- `cd /var/www/html`
- Create `index.php`:
```
cat > /var/www/html/index.php << 'EOF'
<?php
echo "HELLO SYS255</br>";
for($x=1; $x <= 10; $x++)
{
  echo "X is now: $x</br>";
}
?>
EOF
```
- `cat /var/www/html/index.php` to confirm the code
## Step 8: Browse to the PHP page
 
- On wks02: `http://web01-yourname/index.php`
- Use the hostname, not the IP
- The loop output should render in the browser