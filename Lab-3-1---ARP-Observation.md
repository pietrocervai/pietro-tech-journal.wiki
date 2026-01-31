# ARP Lab Journal

## Brief Summary
In this lab, we used **Wireshark** to see how **ARP (Address Resolution Protocol)** works by analyzing its packets.  
The lab was done on **Windows**, and I plan to add the **Linux** part when possible.

## Tools Used
- **Wireshark** – for packet capture and analysis  
- **Windows Terminal / Command Prompt** – to run commands like `arp` and `ping`  

## Analyzing an ARP Request on Windows
1. Open the **Terminal**.  
2. Clear the ARP cache with:  
   ```
   netsh interface ip delete arpcache
   ```  
3. Start a capture in **Wireshark**.  
4. Clear the ARP cache again.  
5. Ping a system not currently in your ARP cache:  
   ```
   ping <IP_address>
   ```  
6. Stop the capture in Wireshark.  
7. Apply a filter to show only **ICMP** packets.

## Commands Used
- Clear ARP cache (Windows):  
  ```
  netsh interface ip delete arpcache
  ```  
- Ping a host:  
  ```
  ping <IP_address>
  ```  
 

## Problems in the lab
- On Kali Linux, `arp -d` does **not work alone**; it requires an extra argument. I need to retry and find the missing part.  
- Attempting to filter **ARP** packets when I meant **ICMP** didn’t work.
