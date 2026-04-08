A tipycal computer network uses twisted pair and fiber optic cable to interconnect the LANs. Another media competing for use in higher data-rate LANs is wireless, based on the IEEE 802.11 wireless standard.

## Benefits of Wireless Networks
- Increased mobility and collaboration
- Easier network expansion
- Installation Speed and Simplicity
- Scalability
- A cost-effective networking medium for use in areas that are difficult or too costly to wire.
## IEEE 802.11 Standard
- Institute of Electrical and Electronics Engineers
  - http://www.ieee802.org/
- The IEEE 802.11 wireless LAN standard defines the following:
  - Physical (PHY) Layer
    - How the 1's and 0's move through the air
  - Medium Access Control (MAC) Layer
    - Layer 2 addressing and Collision Avoidance
## Wireless Standards
There are many acronyms for the different flavors of 802.11 WiFi networks, but from a practical perspective, we are interested in:
- How far can the wireless signal reach
- How much data can the signal send
- Is it backwards compatible with other standards
Can think of Standards differentiators like cars:
- A race car can't go far on a tank of gas or carry a lot, but it can go very fast
- An 18-wheel truck can't go very fast, but it can carry a lot of things in it and go a long way
- A station wagon isn't very fast and can't carry as much as 18 wheeler, but it can still go pretty far
### Wireless Standards - Widely Used
<img width="509" height="145" alt="image" src="https://github.com/user-attachments/assets/bdf349ea-9d7b-4e9a-b54e-6162b3c158a7" />

## Wireless Standard Name Changes
802.11 naming conventions are being phased out:  

<img width="330" height="62" alt="image" src="https://github.com/user-attachments/assets/01f006ca-bdf2-4a27-b421-20da2b92ef20" />


Informally:
- WiFi 1 is 802.11 b
- WiFi 2 is 802.11 a
- WiFi 3 is 802.11 g

## Wireless Management Protocols
The wireless management protocols and services are:
- Authentication
  - Determining if someone is who they say
- Allocation
  - Allocating resources to a device
- Data Delivery
  - Ensure data gets to the destination
- Privacy
  - Encryption

## Access Points
The access point is a transmit/receive unit (transmitter) that interconnects data from the wireless LAN to the wired network.  
<img width="268" height="133" alt="image" src="https://github.com/user-attachments/assets/b7f7bce2-3a2c-424b-8230-b785ba27b971" />

## SSID
Service Set Identifier
- Essentially, the "name" of the wireless network
  - Think "Student", "FacStaff", "ChampStudent"
- SSID is used to identify what wireless data traffic is allowed to connect to the network
- The access point uses the SSID to determine if the client is to become a member of the wireless network
- The term used to describe that a wireless connection has been obtained is called an association

## Looks Familiar?
SSIDs are like VLANs for Wireless LANs!  
<img width="325" height="197" alt="image" src="https://github.com/user-attachments/assets/2a055c8d-6056-4d51-873a-4891454a6dde" />

## WiFi Channels
As more and more entities are adding WiFi capabilities
- The available bandwidth becomes more crowded
- And the importance of finding a clear channel grows

## Wi-Fi Interference
Remember:
- Wireless devices are little radio stations
- When there are too many radio stations in proximity, they can interfere with each other

## Wi-Fi Channels - 2.4 GHz
WiFi channels operate primarily at the 2.4 GHz frequency of the spectrum  
There are 11 Channels each 20MHz wide, and a total bandwidth of 100MHz is available  
Math does not add up, so channels overlap!  

To get 11 Channels to fit:
- Each channels's center point is spaced 5MHz from the adjacent channels

## Wi-Fi Security
Wi-Fi Protected Access (WPA2) provides:
- Authentication
and
- Encryption
## Wifi Security - Authentication
WPA2 Athentication:  
- Pre-Shared Key (PSK): Password set for the SSID
> Think Wi-Fi in a CAfe with Password on the board
Or
- Enterprise: Integrated with organization directory
> Think Champ-Student with username/password

## MAnagin AP - Methods
### Direct Control:
- Standalone AP's that are configured independently
- AKA "Fat AP"
- Good for single AP's/small business/home
### Controller-Based:
- AP's get their configuration from a central controller
- Central controller is a hardware appliance or VM in the data center
- Great for multi-AP deployments and widely used
- AKA "Thin AP's"

## Managing AP-Methods
### Cluster:
- Newer method
- AP's connect to each other over the network - from P2P/Mesh
- Make the configuration on 1 AP and distribute it to others
- No controller
- Great for installation with a few AP's and relatively simple config
### Controller-Less
- AP's get their configuration from a cloud-based service
- Supported by a specific vendor, like a "controller in the Cloud."
- Manage through the admin portal
- Increasingly popular (Cisco Meraki, Aruba Central...)