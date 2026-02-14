# Simple Routed Network Lab

## Summary

In this lab we understand how a Layer 3 router works by creating a simple routed network.

What you need:
- 1 Router  
- 2 PCs directly connected to the router  
- 1 Switch  
- 3 PCs connected to the switch  

---

## Step 1 – Configure the Router

1. Place an empty router.
2. Click on it → **Physical tab**.
3. Turn the router **off**.
4. Drag **3 × PT-ROUTER-NM-1CFE** modules (2 PCs + 1 switch).
5. Turn the router **back on**.

### Cabling

- PC → Router: **Copper Crossover Cable**
- Switch → Router: **Copper Straight-Through Cable**

### Enable Interfaces

1. Click the router.
2. Go to **Config tab**.
3. Under **Interfaces**, select each FastEthernet.
4. Turn **Port Status: On** for all interfaces.

---

## Step 2 – Configure the Switch

1. Place an empty switch.
2. Click it → **Physical tab**.
3. Turn the switch **off**.
4. Drag **PT-Switch-NM-1CFE** modules if required.
5. Turn the switch **back on**.

⚠ Note: In most Packet Tracer switches, ports are already installed. Modules may not be necessary depending on the model.

---

## Step 3 – Connect the 3 PCs to the Switch

Connect the three computers to the switch using **Copper Straight-Through Cables**.

For detailed instructions, see:  
[[Lab-2-1---Intro-to-Packet-Tracer-and-Deploying-Pinging-Devices]]

---

## Step 4 – Configure Router IP Addresses

We are creating 3 different networks.

Base network: `192.168.0.0`  
For each network, change the **third octet**.

Example structure:

- Network 1 → `192.168.1.1`
- Network 2 → `192.168.2.1`
- Network 3 → `192.168.3.1`

Steps:
1. Click router.
2. Go to **Config tab**.
3. Select each interface.
4. Assign the IP address.
5. Make sure **Port Status is On**.

Subnet mask (all networks):  
`255.255.255.0`

---

## Step 5 – Configure the PCs

For each PC:
1. Click PC.
2. Go to **Desktop tab**.
3. Click **IP Configuration**.
4. Set:
   - IP Address
   - Subnet Mask: `255.255.255.0`
   - Default Gateway (router interface IP)

### Rule

- The **Default Gateway** is the router IP of that network.
- The PC IP must:
  - Match the first 3 octets of the gateway.
  - Have a different last octet.

Example:

If gateway = `192.168.1.1`  
Valid PC IP = `192.168.1.10`

---

## Addressing Table

For the complete addressing table, see:  
[[Variable‐Length-Subnet-Masking]]

---

## Testing Connectivity

1. Click a PC.
2. Go to **Desktop tab**.
3. Click **Command Prompt**.
4. Type:
`ping <destination ip>`
If you receive:
`Reply from ...  
Packets: Sent = 4, Received = 4, Lost = 0`
Then the network is correctly configured

---

## Commands Used
- `ping`

---

## Used Tools
- Cisco Packet Tracer

---

# Example – My Configuration

This is the configuration used in my lab.

### Network 1 (PC directly connected to router)

Router Interface: `192.168.1.1`  
PC IP: `192.168.1.10`  
Default Gateway: `192.168.1.1`

---

### Network 2 (Second PC directly connected to router)

Router Interface: `192.168.2.1`  
PC IP: `192.168.2.10`  
Default Gateway: `192.168.2.1`

---

### Network 3 (Switch Network)

Router Interface: `192.168.3.1`  
Default Gateway (all 3 PCs): `192.168.3.1`

PC 1: `192.168.3.10`  
PC 2: `192.168.3.11`  
PC 3: `192.168.3.12`

---

## Important Note

A router operates at **Layer 3 (Network Layer)** of the OSI model.  
Layer 2 devices are switches.

This lab demonstrates **Layer 3 routing between multiple networks**.

