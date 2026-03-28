In this lab, we created a simple network to explore:
- The **MAC address table** of a switch
- The **ARP table** of computers

---

## Network Topology

![Network Diagram](https://github.com/user-attachments/assets/f8fea75c-8953-4489-9196-ac6224955fba)

> Setup steps are not included here (see previous labs).

---

## Switch MAC Address Table

The switch stores MAC addresses in a table to know **which device is connected to which port**.

### Access the CLI

- Open the switch
- Go to the **CLI**

### Enter Admin Mode

Check your current mode:

- **Admin Mode**
  - `Switch#`

- **User (Normal) Mode**
  - `Switch>`
  - Enter admin mode:
  
```bash
enable
```

- **Config Mode**
  - `Switch(config)#`
  - Exit back to admin mode:
  
```bash
exit
```

---

### Show MAC Address Table

Run:

```bash
show mac-address-table
```

- Displays:
  - MAC addresses
  - Associated ports
  - VLAN info (if present)

### Example

![MAC Table Example](https://github.com/user-attachments/assets/02500679-0ab1-48fd-bd46-7e391c9b8090)

---

## ARP Table (On PC)

The ARP table maps:
- **IP addresses → MAC addresses**

### Open Command Prompt

On a PC, run:

```bash
arp -a
```

- Shows all known IP ↔ MAC mappings

### Example

![ARP Table Example](https://github.com/user-attachments/assets/810773e1-a006-42ea-aeca-d17f120c6f9c)
