## Imagine this scenario
- The company has a 3 Story Office Building
- Workers from Engineering, Marketing, and Accounting are spread across 3 floors
- For security reasons, Engineering, Marketing, and Accounting each require their own network 
- This could be a problem if you needed a switch for each network on every floor

It would be a real mess!  
<img width="485" height="302" alt="image" src="https://github.com/user-attachments/assets/9b2af47e-922f-4158-b4bc-759af501a3a6" />

## Virtual LANs to the rescue
A VLAN is:
- A group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire
- When in fact, they are located on several different LAN segments
- Because VLANs are based on logical instead of physical connections, they are extremely flexible
<img width="371" height="282" alt="image" src="https://github.com/user-attachments/assets/21fedbfe-d0fd-4046-9ac5-9b606abff392" />  

## A bit about VLANs
VLANs define broadcast domains in a Layer 2 network
- A broadcast domain is the set of all devices that will receive broadcast frams originating from any device within the set
- Broadcast domains are typically bounded by routers because routers do not forward broadcast frames 

## A switch with VLANs
<img width="182" height="274" alt="image" src="https://github.com/user-attachments/assets/40548246-e767-457f-9eeb-9e4b6cd59f8b" />
## VLANs Span Switches
<img width="401" height="257" alt="image" src="https://github.com/user-attachments/assets/ca8c4a18-1d2a-4272-ad54-0e45bc8e1593" />

## VLANs and Layer 3
- Traffic cannot pass directly to another VLAN (between broadcast domains) withing the switch or between two switches. To interconnect two different VLANs, you must use routers or Layer 3 switches
- VLANs are often associated with IP subnetworks.
  - For example, all of the end stations in a particular IP subnet belong to the same VLAN. Traffic between VLANs must be routed.
- Engineering, Marketing, Accounting
  - All different subnets

## VLANs and switch interfaces
- When using VLANs, switchports need to be configured/defined for the appropriate VLAN
- Two types of port configuration
  - Access: An access port is for end services. Can only be assigned a single VLAN
  - Trunk: Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLAN to span across multiple switches
    - Trunk ports "tag" the packets with the VLAN id #
    - The VLAN id #'s must be consistent across switches
## Access and Trunk Ports
For example, if we look at this picture, the ports with the Blue and Red computers would be access ports
- Those ports can only be in one VLAN
- Either VLAN 10 (Blue) or VLAN 20 (Red)
The ports connecting the two switches are Trunked
- Those ports can send packets on multiple VLANs (10 and 20)
<img width="310" height="78" alt="image" src="https://github.com/user-attachments/assets/f0f4ebe1-a21d-4d11-a73a-f4515d9463b9" />


