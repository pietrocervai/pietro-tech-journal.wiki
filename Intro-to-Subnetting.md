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

# Page 10 Intro to subnetting, keep going tomorrow