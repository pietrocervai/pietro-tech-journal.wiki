## Brief Summary of the Lab
This lab expands on a previous lab ([[Lab-3-1---ARP-Observation]]) by analyzing **Layer 2 broadcast behavior** during network communication.  
Using packet captures, the goal is to observe how ICMP traffic is handled and how devices communicate on the local network.

## Tools Used
- **Wireshark**
- **Windows Command Prompt**

## Instructions
The procedure follows the same structure as the previous lab:
1. Start a packet capture in Wireshark
2. Send ICMP traffic using `ping`
3. Stop the capture
4. Apply an ICMP display filter
5. Analyze the captured packets

## Commands Used
- ```ping <destination IP>```
- Wireshark display filter: `icmp`

## What Went Wrong
The lab requires pinging a partner’s machine. However, **Windows Firewall blocks incoming ICMP Echo Requests by default**.  
Because of this, only the **ICMP Echo Requests** are visible in Wireshark, while **no Echo Replies** are received.
