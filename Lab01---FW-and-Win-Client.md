## Objective

Set up virtual firewall (fw01) and Windows client (wks01) so they can reach each other and the internet.

## Step 1: Check network plan

*(Picture: architecture diagram)*

## Step 2: Set fw01 net0 = WAN

- Open fw01 VM settings in Proxmox
- Edit Network Device (net0)
- Bridge = your section's WAN
- Write down MAC address

*(Picture: net0 settings)*

## Step 3: Set fw01 net1 = LAN

- Edit Network Device (net1)
- Bridge = your section's LAN
- Write down MAC address

*(Picture: net1 settings)*

## Step 4: Power on fw01, open console

*(Picture: pfSense console menu)*

## Step 5: Assign interfaces

- Option 1 in console
- Match MAC addresses to WAN/LAN
- No VLANs
- Confirm assignment

## Step 6: Set WAN IP

- Option 2 → WAN
- No DHCP
- IP = your assigned WAN IP (from Canvas)
- Subnet = /24
- Gateway = 10.0.17.2
- DNS = 10.0.17.2
- No IPv6, no DHCP server, no HTTP

## Step 7: Set LAN IP

- Option 2 → LAN
- No DHCP
- IP = 10.0.5.2
- Subnet = /24
- No gateway
- No IPv6, no DHCP server, no HTTP

## Step 8: Set wks01 network adapter = LAN

- Edit wks01 VM network settings
- Bridge = your section's LAN

*(Picture: wks01 network settings)*

## Step 9: Rename wks01

- This PC → Properties → Change Settings → Change
- Name: wks01-yourfirstname

## Step 10: Create new local admin account

- Add new local administrator user
- Log into new account

## Step 11: Set wks01 static IP

- IP: 10.0.5.100
- Subnet: 255.255.255.0
- Gateway: 10.0.5.2
- DNS: 10.0.5.2

*(Picture: IPv4 properties window)*

## Step 12: Log into pfSense web GUI

- Browser on wks01 → 10.0.5.2
- Login: admin / your console password

*(Picture: pfSense login page)*

## Step 13: Run setup wizard

- Hostname: fw1-yourfirstname
- Domain: yourfirstname.local
- Primary DNS: 8.8.8.8
- WAN page: uncheck "Block private networks from entering via WAN"
- Set root password

## Step 14: Test fw01 internet access

- Console → option 8 (shell)
- `ping -c 1 champlain.edu`
- `exit`

*(Picture: ping result — Deliverable 1)*

## Step 15: Test wks01 PowerShell

- Open PowerShell
- Run: `whoami`, `hostname`, `ping -n 1 google.com`, `ipconfig`

*(Picture: PowerShell output — Deliverable 2)*

## Step 16: Test wks01 browser

- Chrome → champlain.edu

*(Picture: browser + VM window banner — Deliverable 3)*

## Step 17: Trace route

- `tracert -h 3 champlain.edu`

*(Picture: tracert hops 1-3 — Deliverable 4)*

## Step 18: List 3 unfamiliar terms/steps

-
-
-

## Observations

## Issues / Troubleshooting

## Conclusion