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
