## Local Area Network
Remember, a LAN allows connections between devices on the same local network

- This means that devices on a LAN can only communicate "NIC-to-NIC"
- NICs will only pay attention to packets with their own MAC addresses as the Destination MAC
- OR - Layer 2 Broadcasts with all FF's in the Destination MAC

## LAN - HUBs
LANs have evolved from a linear bus to a "Star" Bus, which takes the linear model and puts it in a star topology with Hubs.

### Hubs
Hubs are "dumb" Layer 1 Devices, they don't inspect any packet addresses - Just send all packets out all ports  

In this example, the packet for PC3 (MAC address) will go to all PCs  
The NICs will accept or discard based on the MAC  
<img width="461" height="331" alt="05" src="https://github.com/user-attachments/assets/f6985065-484f-46f3-a5a2-9ff160b26845" />

## LAN - Switches
Most modern LANs use a "switched star" topology    
In these networks, switches connect devices  
Switches are Layer 2 devices, and inspect packets for MAC addresses  
They keep track of which MAC addresses are connected to which physical ports

### Switch Lookup Tables
Switches store MAC addresses and Port information in a table
- Different Names for table
  - CAM Table
  - MAC Table
  - Lookup Table
- In this example:
  - C sending to A
  - Switch know to just send to port 2
![Legacy-Ethernet-Switches-Work-Paul-2013](https://github.com/user-attachments/assets/1fb72c14-576a-4f0d-a766-88089d9f1d8f)
Learn addresses by watching packets  
When the switch is first turned on, it acts like a hub until table is built.
<img width="780" height="439" alt="NetBlog11Fig1" src="https://github.com/user-attachments/assets/2fc2df91-6ff3-482d-859d-488befa2a598" />
When switches don't know a MAC, they will flood out all ports (like a hub)

## Hubs versus Switches
- Ethernet Hubs (almost obsolete)
  - Layer 1 device - Examine only the bits
  - Whatever comes in one interface is forwarded out to all other interfaces (except the one it came in on)
  - Half-duplex interfaces, only one device can send, or we have a collision
- Ethernet Switches
  - Layer 2 device - Examine Ethernet frames
  - Mac Addresses Tables - Filter or flood Ethernet frames
    - Flood - Ethernet broadcast and unknown unicasts
    - Unknown unicast is when the Destination MAC addresses in not in the switch's MAC address table
  - Full-duplex interfaces - Can both send and receive at the same time - NO collisions

### How do systems in a LAN find each other's MAC addresses?
## With ARP (Address Resolution Protocol)
**Scenario:** C1 communicates with C3  

- **Step 1:** C1 wants to send data to C3  
- **Step 2:** C1 knows only C3’s **IP address** (or hostname), not its **MAC address**  
- **Step 3:** Network Interface Cards (**NICs**) process frames using **MAC addresses**  
- **Step 4:** C1 sends an **ARP broadcast** to all devices on the local network  
- **Step 5:** The ARP request asks: *Who has IP `192.168.1.12`?*  
- **Step 6:** C3 responds **directly** to C1 with its **MAC address**

### ARP Cache
It would be inefficient to ARP Broadcast for the same IP over and over again  
Operating Systems use ARP Cache to store the MAC addresses of recently resolved IP addresses  
ARP command will show info on the cache
 
### ARP and Default Gateway
What happens when a system tries to connect to a system on a different network?  

The sustem send an ARP request to the Default Gateway
- The Layer 2 Header (Source and Destination MAC) are always addressed for direct NIC-to-NIC communication
- So even if the packet is intended for Google, the destination MAC will always be the next NIC
- As a packet crosses networks, the Layer 3 Header (IP) stays the same, but:
  - The Layer 2 Header (MAC) is rewritten as it crosses each router
### ARP and "Broadcast Domains"
So, if systems need to ARP broadcast whenever they want to talk to a new system on the same network, how large can those networks be?

On modern networks, ARP abd other broadcasts will cause problems with more than a few thousand hosts.  
One of the reasons we create different networks  
These networks are connected by routers