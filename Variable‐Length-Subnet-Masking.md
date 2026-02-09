| Elevation | Hosts | Subnet Mask |
| ----------- | ----------- | ----------- |
| 2<sup>0</sup> | 1 | /32 | 255.255.255.1 |
| 2<sup>1</sup> | 2 | /31 | 255.255.255.2 |
| 2<sup>2</sup> | 4 | /30 | 255.255.255.4 |
| 2<sup>3</sup> | 8 | /29 | 255.255.255.8 |
| 2<sup>4</sup> | 16 | /28 | 255.255.255.16 |
| 2<sup>5</sup> | 32 | /27 | 255.255.255.32 |
| 2<sup>6</sup> | 64 | /26 | 255.255.255.64 |
| 2<sup>7</sup> | 128 | /25 | 255.255.255.128 |

## Subnetting Example

We want to create **3 subnets** from the network **192.168.10.0/24**.  
The required number of hosts per subnet is **100, 50, and 10**.

Using standard subnet sizes:
- 100 hosts → requires **128 addresses**
- 50 hosts → requires **64 addresses**
- 10 hosts → requires **16 addresses**

### Address Rules
- **First usable address**: the network address + 1  
  - Example: `192.168.10.0 → 192.168.10.1`
- **Last usable address**: two addresses before the next network  
  - Example: next network `192.168.10.128 → last usable 192.168.10.126`
- **Broadcast address**: the last address before the next network  
  - Example: next network `192.168.10.128 → broadcast 192.168.10.127`

| Hosts | Subnet mask | Octet | Increment | Network Address | Subnet mask | 1<sup>st</sup> usable address | Last usable address | Broadcast address |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 100 | /25 | 4 | 128 | 192.168.10.0 | /25 | 192.168.10.1 | 192.168.10.126 | 192.168.10.127 |
| 50 | /26 | 4 | 64 | 192.168.10.128 | /26 | 192.168.10.129 | 192.168.10.190 | 192.168.10.191 |
| 20 | /28 | 4 | 16 | 192.168.10.192 | /28 | 192.168.10.193 | 192.168.10.206 | 192.168.10.207 |
|  |  |  |  | 192.168.10.208 | /28 |  |  |  |
|  |  |  |  |  |  |  |  |  |
