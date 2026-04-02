In this lab, we configure and use **VLANs (Virtual Local Area Networks)**.

---

## Network Topology

![Network Diagram](https://github.com/user-attachments/assets/0973114b-2d15-437c-8269-0c6f258cbd55)

> You can download this topology from Canvas or recreate it yourself.

---

## Configuring the Switches

### Create VLANs

1. Click on the first switch
2. Go to **Config → VLAN**
3. Add VLANs by assigning a number and a name:

   - VLAN `10` → `ENG`
   - VLAN `20` → `MKT`
   - VLAN `30` → `ACT`

---

### Configure Trunk Ports

4. Go to **GigabitEthernet interface**
5. Set the port to **Trunk Mode**
6. Allow all VLANs on the trunk

7. Repeat for:
   - Every uplink port
   - Every connection between switches

---

### Repeat for All Switches

- Each switch must have:
  - Same VLANs created
  - Correct trunk configuration

---

## Connecting Devices

### Assign IP Addresses

Each VLAN is its **own network**:

- Devices in the same VLAN:
  - Share the **same network**
  - Use the **same default gateway**
- Devices in different VLANs:
  - Cannot communicate without routing

---

### Network Setup (Example)

- **ENG (VLAN 10)**
  - Network: `192.168.10.0/24`
  - Gateway: `192.168.10.1`

- **MKT (VLAN 20)**
  - Network: `192.168.20.0/24`
  - Gateway: `192.168.20.1`

- **ACT (VLAN 30)**
  - Network: `192.168.30.0/24`
  - Gateway: `192.168.30.1`

---

### Connect PCs

1. Assign:
   - IP address
   - Default gateway

2. Connect PCs to switches:
   - Use the **same ports configured for VLANs**

3. Connect switches together:
   - Use a **crossover cable**

---

## Testing the Network

- Ping devices within the same VLAN:

```bash
ping [IP_ADDRESS]
```

### Expected Result

- Same VLAN → **Ping works**
- Different VLAN → **Ping fails** (no routing configured)
