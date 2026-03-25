## DHCP - Dynamic Host COnfiguration Protocol
What network configuration information does a client need to communicate on the network?
- IP Address
- Subnet Mask
- Default Gateway/Default Router
- DNS Server Address

You are not entering these info when you connect to a Café's wifi, DHCP is a protocol that will assign that info  

It's used to assign IP addresses to hosts dynamically (automatically)
- Also includes additional network configuration

DHCP Server runs a service to assign and track IP addresses  
The steps to receive an IP config from a server are often referred to as DORA

## DHCP Initialization Operations
DHCP Initialization Operations fall into four phases:
- Discover
  - Client attempts to discover a DHCP server
- Offer
  - IP lease offer from server to client
- Request
  - Client requests to use the IP lease sent by the server
- Acknowledgment
  - Server sends an acknowledgement to the client that the lease was accepted

### Why 4 STeps (DORA) instead of 2 (DO)?
Why does DHCP require a four syep process?
Why not just?
- I need an IP address (Discover - client to server)
- OK, here you go (Offer - server to client)

Because:
- Multiple DHCP servers for redundancy, a client could get multiple offers 
- With just DO, an attacker could spoof lots of DHCP requests
  - Without a confirmation process, the server would assign all the available IP's
- That means legitimate clients can't get IP's, aka Denial-of-Service!

## DECP Leases
- DHCP assignments are only valid for certain period of time, called the "lease time"  
- Clients must "renew" their IP address with the DHCP server if they want to keep using it  
- Prevents systems from typing up afftesses if they are no longer on the network

## So, how long should DHCP leases last?
It depends...
- How frequently do clients join and leave the subnet?
  - Wireless in the Dining Hall vs.
  - Lab machines in Foster or Skiff
- Highly static subnets could have lease times in hours or days
  - Like our lab systems
  - Reduces broadcast traffic and potential address changes on clients
- Highly dynamic subnets could have lease times in minutes
  - Like Dining hall Wireless
  - Prevents the server from continuing to hold leases long after the client has left the network

## DHCP: Renewal and Rebinding
DCHP Operations:
- Initialization (DORA)
- Renewing
  - Process for the client to request continued use(renewal) of its lease
- Rebinging
  - If the client does not hear back from the original DHCP server, will broadcast a request (Rebind) to see if another DHCP server will let it use the same IP address


