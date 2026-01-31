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

