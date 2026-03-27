# OSPF Lab Notes

In this lab, we enable **OSPF (Open Shortest Path First)** on routers in a network.

---

## What is OSPF?

- OSPF is a **link-state routing protocol** used to find the best path between networks.
- It is an **Interior Gateway Protocol (IGP)**.
- It calculates routes based on:
  - Link **cost**
  - **Bandwidth (speed)**
  - Network **congestion**

### Wildcard Mask

- Opposite of a subnet mask:
  - `0` → match the network
  - `1` → ignore the bit

Example:
- Subnet mask: `255.255.255.0`
- Wildcard mask: `0.0.0.255`

### Area ID

- Defines logical groups of routers.
- Routers in the same area:
  - Share **detailed information**
- Routers in different areas:
  - Share **summarized information**
- Range: `0 – 4294967295`
- **Area 0** = backbone (all areas must connect to it)

---

## How OSPF Works

1. Each router gets a **Router ID (RID)**:
   - Manually configured OR
   - Automatically chosen:
     - Highest loopback IP
     - Otherwise highest interface IP

2. Routers discover **neighbors** (directly connected routers).

3. Routers exchange **LSAs (Link-State Advertisements)**:
   - Information about their links
   - Sent to all routers (**LSA flooding**)

4. All routers build the **LSDB (Link-State Database)**.

5. OSPF runs the **SPF algorithm (Shortest Path First)**:
   - Creates a **shortest-path tree**

6. Routing table is updated with best paths.

7. Process repeats **only when changes occur**.

---

## Network Topology

(Same setup as the last lab)

![Network Diagram](https://github.com/user-attachments/assets/0b9e8d64-9e75-47ac-aa84-78d2c0722463)

---

## Configuring OSPF

### 1. Enter Configuration Mode

```bash
enable
```
```bash
config terminal
```

### 2. Enable OSPF

```bash
router ospf 1
```

- `1` = process ID (local to the router)

### 3. Add Networks

```bash
network [NETWORK_IP] 0.0.0.255 area 0
```

- Replace `[NETWORK_IP]` with the correct network
- Adjust wildcard mask if needed

### 4. Repeat

- Do this for **every router**
- Add **all directly connected networks**

---

## Verification

### Check Neighbors

```bash
show ip ospf neighbor
```

- Should list connected routers

### Test Connectivity

```bash
ping [IP_ADDRESS]
```

- Try pinging other PCs