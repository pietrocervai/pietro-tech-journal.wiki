## Summary of the Lab
In this lab, we learned how MAC addresses work in a local network and how devices communicate inside a LAN.
We also used Wireshark to capture and analyze ICMP (ping) packets.

---

## How to Ping the Default Gateway
1. Open the Command Prompt.
2. Run:
   `ipconfig /all`
3. Find and record the Default Gateway IP address of the Ethernet adapter.
4. Open Wireshark.
5. Start a capture on the Ethernet interface.
6. Go back to the Command Prompt and run:
   `ping <default_gateway_ip>`
7. When the ping finishes, stop the capture in Wireshark.

---

## Inspecting the Capture in Wireshark
1. In the display filter bar, type:
   `icmp`
2. Click on an ICMP Echo Request packet.

   - Source MAC address → this is the MAC address of your computer (workstation NIC)
   - Destination MAC address → this is the MAC address of the default gateway (router interface)
3. Click on an ICMP Echo Reply packet.

   - Source MAC address → this is the MAC address of the default gateway (router interface)
   - Destination MAC address → this is the MAC address of your computer (workstation NIC)


This helps identify the MAC address of the workstation and the MAC address of the default gateway.

---

## How to Ping an Outside LAN Address
1. Repeat the same steps as before.
2. This time, in the Command Prompt, run:
   `ping www.timeslive.co.za`
3. Stop the capture in Wireshark when the ping finishes.
4. Find the first IPv4 address returned by the website.
5. Filter the capture using:
   `icmp`

## Commands
### On Windows Command Prompt
- To see IP information and default gateway:
`ipconfig /all`
- To ping the default gateway:
`ping <default_gateway_ip>`
- To ping an outside website:
`ping www.timeslive.co.za`

### In Wireshark
- To filter only ICMP packets:
`icmp`


