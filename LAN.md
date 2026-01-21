A LAN is a computer network that spans a relatively small area. Most often, a LAN is confined to a single room, building, or group of buildings; however, one LAN can be connected to other LANs over any distance

The two most common technologies used on modern LANs are:
- Ethernet: Protocol and standards used for "wired" communications
- Wi-Fi: Protocol and standards used for "wireless" communications

## Wired LAN Topologies
The topology is the network architecture used to interconnect the networking equipment

### Bus Topology
Common in original Ethernet networks that used coaxial cable, the cable would string one device to the next

Pros:
- Simple
- Used fewer cables

Cons:
- Break in cable...The whole network is down!

### Mesh Topology
Network devices are heavily interconnected

Pros:
- Highly Redundant Paths
- "Fault Tolerant"
  - Network stays up if a cable fails

Cons:
- Complicated cabling, and lots of it (expensive)
- Does not "scale" well
  - Imagine 500 devices!

### Star Topology
Very common in modern LANs

Pros:
- Cable break only affects the node!
- Nodes don't have to share a cable to the central device

Cons:
- Uses lots of cabling
- If the central device fails, the network is down

### Star-Mesh Hybrid Topology
In the modern Enterprise Network - we see a Star-Mesh Hybrid

- Balance of efficiency and redundancy

- Star is used to connect user devices
- But backbone devices are meshed