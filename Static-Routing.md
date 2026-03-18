# Why Routing?

- Routers are devices that transfer packets between different networks  
  - IP networks use the **Net ID** portion of the IP address to identify the specific network  

- Having no routers would be like having no post offices  
  - There would be only **1 ZIP code** for the entire network  
  - All systems would be in the same **broadcast domain**  
  - Broadcast protocols like **ARP** would go to all systems  

<img width="550" height="367" alt="image" src="https://github.com/user-attachments/assets/5c97744d-70b6-4522-a24b-cf7761eeae97" />

---

## Why Routing (How it Works)

- Routers inspect the **Layer 3 header** of packets  
- They make decisions based on the **IP address** in the packet  

### Example Scenario

- You have two routers, each with two networks connected  
- A PC in **Network 1** tries to communicate with a PC in **Network 4** → the ping fails  

**Solution:**
- Connect the two routers using a new network (**Network 5**)  

<img width="451" height="150" alt="image" src="https://github.com/user-attachments/assets/bbfc8c56-35c4-46ed-a8c6-f03454e4397e" />

### What happens now?

- A computer in Net 1 sends a packet to Net 4  
- Router 1 says:  
  - I know how to handle packets for **Net 1, Net 2, and Net 5**  
  - But I don’t know anything about Net 4  

---

## Switching vs Routing Tables

### Switching (Layer 2)
- Looks at **Layer 2 headers (MAC addresses)**  
- Switches keep track of:
  - MAC addresses  
  - The ports they are connected to  
- Forwards frames to the correct port based on MAC  

### Routing (Layer 3)
- Builds a table of:
  - Network IDs  
  - Next-hop router IPs  
- Inspects packets for the **Net ID (IP address)**  
- Forwards packets to the **next router**  

> Routers do NOT need to know the full path, only the next hop.

---

## Routing Tables

At a minimum, routing tables contain:

- **Network Address** → the destination network  
- **Subnet Mask** → defines how many bits are in the Net ID  
- **Next Hop** → IP of the next router to reach that network  
- **Interface** → which router interface to send the packet out of  

They may also include:
- Distance (number of hops)  
- Preference (if multiple routes exist)

---

## How Routing Tables Are Built

### Static Routing
- Manually configured by network administrators  
- Example: ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1  
- Does NOT scale well  
  - Imagine configuring hundreds of networks on dozens of routers  

### Dynamic Routing
- Routers use protocols to share routing information with neighbors  
- Automatically updates routing tables  

---

## Example with Static Routes

### Router 1 says:
- I know:
  - Net 1  
  - Net 2  
  - Net 5  
- I don’t know:
  - Net 3  
  - Net 4  

**Solution:**
- Add a static route:
  - Send packets for Net 3 and Net 4 → to Router 2 via Net 5  

---

### Router 2 says:
- I know:
  - Net 3  
  - Net 4  
  - Net 5  
- I don’t know:
  - Net 1  
  - Net 2  

**Solution:**
- Add a static route:
  - Send packets for Net 1 and Net 2 → to Router 1 via Net 5  