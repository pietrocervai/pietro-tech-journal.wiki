## Routing Tables
At a minimum, router tables need to have:
- Network Address
  - The address of a network
- Subnet Mask
  - The subnet mask for that network, so it knows how many bits are in the Net ID
- Next Hop
  - IP address of a neighboring router, it can send the packet to reach the network
- Interface
  - Which of the routers' own physical interfaces it can send the packet out to reach the Next Hop

May also contain other data like distance (how many hops to the network) and preference if there are more than one entries for the same route

## How are Routing tables built 
### Static:
- Network admins can type them into the router configuration
- e.g.: ip route 192.168.4.0 255.255.255.0 192.168.3.2 Fa0/1
- Does not scale well, imagine having to do that for 100's of networks

### Dynamic:
- Use protocols so that the routers can send routing table information to their neighbors

## Why use Routing Protocols
Imagine creating Static Routes for this network!
- Have to add manual statements on every router

**Routing Protocols** allow routers to  "talk" to each other
- Dynamic/automatic creation of tables

## Routing Protocols
- Routing protocols are just that, protocols!
- Routers use the protocols to send info (packets) to one another about network and how to access them
- Routers use the info to build their routing tables

RIP as a Routing Protocol
- Routing Information Protocol

- Routers use "routing protocols" to exchange routing information with each other
  - IGP is used to refer to the process running on the router