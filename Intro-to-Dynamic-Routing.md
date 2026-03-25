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

## How are routing tables built 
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
- Routers use the protocols to send info (packets) to one another about network and how to access it
- Routers use the info to build their routing tables

RIP as a Routing Protocol
- Routing Information Protocol

- Routers use "routing protocols" to exchange routing information with each other
  - **IGP** is used to refer to the process running on routers inside an organization's network
  - **EGP** is used to refer to the process running between routers bordering directly connected ISP networks

## What is an IGP
Interior Gateway Protocol
- Within an organization
- Carries information about internal infrastructure prefixes
- Widely used IGPs:
  - RIPv2
  - OSPF
  - ISIS
## What is an EGP
Exterior Gateway Protocol
- Used to convey routing information between organizations
- De-coupled from the IGP
- The current widely used EGP is BGP (Border Gateway Protocol)

### Why do we need an EGP
- Scaling to a large network
  - Hierarchy
  - Limit the scope of failure
- Define Administrative Boundary
- Policy
  - Control reachability of prefixes
  - Merge separate organizations
  - Connect multiple IGPs

## Dynamic IGP Types
Distance Vector, like RIP v2!
- Routers send out broadcasts/multicasts with their routing table
- Other routers listen and update their tables accordingly
- Typically send tables every 30-60 seconds
- Routing preference is based solely on Hops (how many routers between networks)

It is very easy to configure, great for simple/smaller networks, but...  
It's noisy (lots of broadcasts), slow to converge, and does not scale to large or complex networks

## Link State IGP
Alternative to Distance Vector protocols like RIP
- More popular method for IGP
- Routers figure out who their neighbor is
- After initial convergence, only send Hello's (keep-alives) and Link State updates with changes
- Uses more advanced route selection metrics (notably bandwidth)
- Open Shortest Path First (OSPF) is the most popular IGP