## Octect 4
| Elevation | Hosts | Subnet Mask |
| ----------- | ----------- | ----------- |
| 2<sup>0</sup> | 1 | /32 |  |
| 2<sup>1</sup> | 2 | /31 |  |
| 2<sup>2</sup> | 4 | /30 |  |
| 2<sup>3</sup> | 8 | /29 |  |
| 2<sup>4</sup> | 16 | /28 |  |
| 2<sup>5</sup> | 32 | /27 |  |
| 2<sup>6</sup> | 64 | /26 |  |
| 2<sup>7</sup> | 128 | /25 |  |
## Octect 3
| Elevation | Hosts | Subnet Mask | Third Octect |
| ----------- | ----------- | ----------- | ----------- |
| 2<sup>8</sup> | 256 | /24 | 1 |
| 2<sup>9</sup> | 512 | /23 | 2 |
| 2<sup>10</sup> | 1024 | /22 | 4 |
| 2<sup>11</sup> | 2048 | /21 | 8 |
| 2<sup>12</sup> | 4096 | /20 | 16 |
| 2<sup>13</sup> | 8192 | /19 | 32 |
| 2<sup>14</sup> | 16384 | /18 | 64 |
| 2<sup>15</sup> | 32768 | /17 | 128 |
## Subnetting Example
We want to create **3 subnets** from the network **192.168.10.0/24**.  
The required number of hosts per subnet is **100, 50, and 10**.
Using standard subnet sizes:
- 100 hosts → requires **128 addresses**
- 50 hosts → requires **64 addresses**
- 10 hosts → requires **16 addresses**

| Hosts | Subnet mask | Octet | Increment | Network Address | Subnet mask | 1<sup>st</sup> usable address | Last usable address | Broadcast address |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 100 | /25 | 4 | 128 | 192.168.10.0 | /25 | 192.168.10.1 | 192.168.10.126 | 192.168.10.127 |
| 50 | /26 | 4 | 64 | 192.168.10.128 | /26 | 192.168.10.129 | 192.168.10.190 | 192.168.10.191 |
| 20 | /28 | 4 | 16 | 192.168.10.192 | /28 | 192.168.10.193 | 192.168.10.206 | 192.168.10.207 |
|  |  |  |  | 192.168.10.208 | /28 |  |  |  |
|  |  |  |  |  |  |  |  |  |
### Address Rules
- **First usable address**: the network address + 1  
  - Example: `192.168.10.0 → 192.168.10.1`
- **Last usable address**: two addresses before the next network  
  - Example: next network `192.168.10.128 → last usable 192.168.10.126`
- **Broadcast address**: the last address before the next network  
  - Example: next network `192.168.10.128 → broadcast 192.168.10.127`
## Example using *third octect*
We want to create **3 subnets** from the network **10.10.0.0/22**.  
The required number of hosts per subnet is **500, 200, and 100**.
| Hosts | Subnet mask | Octet | Increment | Network Address | Subnet mask | 1<sup>st</sup> usable address | Last usable address | Broadcast address |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 500 | /23 | 3 | 2 | 10.10.0.0 | /23 | 10.10.0.1 | 10.10.1.254 | 10.10.1.255 |
| 200 | /24 | 3 | 1 | 10.10.2.0 | /24 | 10.10.2.1 | 10.10.2.254 | 10.10.2.255 |
| 100 | /25 | 4 | 128 | 10.10.3.0 | /25 | 10.10.3.1 | 10.10.3.126 | 10.10.3.127 |
|  |  |  |  | 10.10.3.128 |  |  |  |  |
|  |  |  |  | 10.10.3.128 | /25 | 10.10.3.129 |  |  |
|  |  |  |  |  |  |  |  |  |