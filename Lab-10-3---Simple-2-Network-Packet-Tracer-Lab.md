In this lab, we:
- Observe **network traffic** in Packet Tracer
- Learn how to **save a router configuration**

---

## Network Topology

![Network Diagram](https://github.com/user-attachments/assets/9313c020-541c-4e9f-996a-0c082faedd78)

> Setup steps are not included here. Follow the instructions in the [previous lab](https://github.com/pietrocervai/pietro-tech-journal/wiki/Lab-5-1---Routing-Lab)


---

## Observing Network Traffic

### On the Laptop

1. Go to **Desktop**
2. Open **Web Browser**
3. Enter the IP address of a device on another network  
   - Example: `192.168.1.10`
4. Click **Go**

---

### Simulation Mode

1. Switch to **Simulation Mode** (bottom right)
2. Use **Capture/Forward**
3. Continue until you see an **HTTP packet**
4. Click on the packet to inspect it

### What You Can See

Inside the packet:
- **Source MAC Address**
- **Destination MAC Address**
- **Source IP Address**
- **Destination IP Address**

This helps you understand how data moves through the network step-by-step.

---

## Saving Router Configuration

By default, router configs are **not saved** after reboot. You must store them in **NVRAM**.

### Using the GUI

1. Open the router
2. Go to **Config Tab**
3. Click **Global Settings**
4. Under **NVRAM → Save**

---

### Verify Configuration

After saving:
- Turn the router **off and on**
- Check if settings are still there

Run:

```bash
show ip int brief
```

- Confirms interface IP addresses are saved
