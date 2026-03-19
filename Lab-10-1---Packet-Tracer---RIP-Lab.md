
Starting from the same setup as lab 8-1
<img width="886" height="445" alt="image" src="https://github.com/user-attachments/assets/0b9e8d64-9e75-47ac-aa84-78d2c0722463" />  

This time instead of using static routing, we're using RIPv2, in the lab we'll have to enable it on a router, advertise networks with it and also observer and inspect RIPv2 Packets

The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices.

Lab:
1. Get into the CLI of the first router
```dash
enable
config terminal
```
2. Enable RIP in the router
```dash
router rip
```
3. Specify the version
```dash
version 2
```
4. Now tell the specific network directly connected to the router
```dash
network [Network IP]
```
You're done! To test if it works try to ping a PC on another network
You can also see all of the network in the table by exiting the config mode and typing 
```dash
show ip route
```

