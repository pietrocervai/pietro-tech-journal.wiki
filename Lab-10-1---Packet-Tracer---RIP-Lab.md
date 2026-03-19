Starting from the same setup as lab 8-1

<img width="886" height="445" alt="image" src="https://github.com/user-attachments/assets/0b9e8d64-9e75-47ac-aa84-78d2c0722463" />

---

## Overview

This time, instead of using static routing, we are using **RIPv2**.
In this lab, you will:

* Enable RIPv2 on a router
* Advertise networks
* Observe and inspect RIPv2 packets

### What is RIP?

The **Routing Information Protocol (RIP)** is one of the oldest distance-vector routing protocols.

- Uses **hop count** as a routing metric
- Maximum hop count: **15**
- Hop count **16 = unreachable (infinite distance)**
- Prevents routing loops using this hop limit

Despite its limitations, RIP is effective for **basic routing between networks**.

---

## Lab Steps

1. Access the router CLI config

```bash
enable
configure terminal
```

2. Enable RIP

```bash
router rip
```

3. Set RIP version to 2

```bash
version 2
```

4. Advertise directly connected networks

```bash
network [NETWORK_IP]
```

You're done!

---

## Testing

To verify connectivity, try pinging a device on another network.


## Check Routing Table

Exit configuration mode and run:

```bash
show ip route
```

---

## Inspect RIP Activity (Simulation Mode)

1. Switch to **Simulation Mode**
2. In the **Event List Filters**:

   - Click `Show All/None`
   - Click `Edit Filters` and select `RIP`
3. Press the **Play** button (increase speed if needed)
4. Click on an event (e.g., RIPv2 packet from R1 to R2)
5. Open the **PDU Details** tab
6. Scroll down to inspect packet details