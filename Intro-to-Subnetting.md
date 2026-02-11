## IP Addresses and Subnetting

Most modern networks have two types of addresses
- MAC Addresses:
  - Layer 2
  - "Burned" into the NIC
  - Used by NIC to "Pick up" 
- IP Addresses
  - Layer 3
  - Assigned by Network Admin
  - It is the "Street address and Zipcode" that uniquely identifies a host on the network

## IP Address
- 32-bit number - just a string of 32 1's and 0's
- Typically displayed as four 8-bit numbers with dots in between
  - Called dotted decimal notation
  - Each 8-bit number is called an octet
Computer sees: `10000001101010100001001011011100`
We interpret as dotted decimal: `129.170.18.220`
- The highest value in an octet is 255

## Network Addressing: IP Address
- IP Address includes both the Network ID and Host ID
- Net ID is always at the beginning of the address
  - IP address is always 32 bits
  - Net ID can be different lengths, anywhere from 8 to 30 bits
  - Host ID is whatever is left over
  - Subnet Mask defines how many bits are in the Net ID

### Example
Binary IP Address: `10000001101010100001001011011100`
Translated to dotted decimal: `129.170.18.220`
Subnet mask is /24, which means the first 24 bits are the Network ID
- Network ID is `129.170.18`
- Host ID is `220`

## Subnet Mask
The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address is either the:
- Network (1) or
- The host (0) portion.

The Subnet Mask indicates how many bits are used for the Network and how many for the Host

## Network Prefixes
- Prefix Mask (aka CIDR Notation)
  - the address is followed by a number that represents the number of bits (prefix length), beginning from the left, that apply to the network
  - A slash (/) is used to separate the address and the prefix length
`192.168.10.2/24` means that the first 24 bits are the network portion, the last 8 bits are the host portion

## Subnetting
Organizations are "assigned" a network address to use on the Internet
- For example Champlain College: `216.63.144.0/20`
- This means that all Champlain IP's have to start with the same 20 bits
- For Hosts, we can use the remaining 12 however we want!

However, most organizations need more than one "network", as we learnt, there are limits to how many hosts can be on a network because too many will cause broadcast issues.  
Therefore, organizations can use some of their host bits to create new networks

- Remember: Champlain can't change the first 20
- But changing the mask to /24 can take some more bits from the host to make more networks
- With /24 as the mask, each of these are now a different networks
  - 216.93.144.0/24
  - 216.93.145.0/24
  - 216.93.146.0/24
  - …
  - 216.93.159.0/24

## Rules about IP Addresses
- All 0's in the Host ID refer to the Network itself, and cannot be assigned to a host
- All 1's in the Host ID are the broadcast, cannot be assigned to a host

## IP Address Classes
- Initially, IP addresses were split up into ranges called "classes"

- Class A = 1.0.0.0 - 127.255.255.255 (SNM = /8)
  - Typically for ISPs and large corporations
- Class B = 128.0.0.0 - 191.255.255.255 (SNM = /16)
  - Typically for universities and medium-sized businesses
- Class C = 192.0.0.0 - 223.255.255.255 (SNM = /24)
  -  Typically for small businesses and home networks
- Classes D and E do exist, but are not applicable here.
  - Multicasting (i.e., streaming and stock market data) and research