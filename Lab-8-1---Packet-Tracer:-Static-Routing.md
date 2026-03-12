Without static routes, routers can't communicate with networks that are not directly connected to them because **they don't know where to send packets**.

This is the network used in this lab:
<img width="886" height="445" alt="image" src="https://github.com/user-attachments/assets/0b9e8d64-9e75-47ac-aa84-78d2c0722463" />  

## Creating a static router
### Configure them
1. Click on R1
  - Go on the CLI tab and go on the "config mode" by running these commands:
```dash
enable
```
```dash
config terminal
```
  - Then run these commands to provide routes to Network 3 and Network 1
```dash
ip route 192.168.30.0 255.255.255.0 10.10.20.2
```
```dash
ip route 192.168.10.0 255.255.255.0 10.10.10.2
```
2. Click on R2
  - Go again into the "Config mode" and run:
```dash
ip route 192.168.10.0 255.255.255.0 10.10.20.1
```
```dash
ip route 10.10.10.0 255.255.255.0 10.10.20.1
```
```dash
ip route 192.168.20.0 255.255.255.0 10.10.20.1
```
3. Blick on R3
  - Go again into the "Config mode" and run:
```dash
ip route 192.168.30.0 255.255.255.0 10.10.10.1
```
```dash
ip route 10.10.20.0 255.255.255.0 10.10.10.1
```
```dash
ip route 192.168.20.0 255.255.255.0 10.10.10.1
```
## How to Write Static Routes for Any Lab

Static routes tell a router **where to send packets** to networks it cannot reach directly. To write a static route, you need three pieces of information:

1. **Destination network** – the network you want to reach (e.g., `192.168.30.0`).
2. **Subnet mask** – defines the size of the network (e.g., `255.255.255.0`).
3. **Next-hop IP address** – the IP of the router interface that leads to the destination (e.g., `10.10.20.2`).

The general syntax is:
```dash
ip route <destination-network> <subnet-mask> <next-hop-ip>
```

### Test
You should now be able to ping devices in other networks.
1. Click on a PC
2. Open the Command Prompt
3. Try to ping a device in another network

If the configuration is correct, the ping should succeed

You can also see every route and network that each router know:
- Click on a **router**
- Open the **CLI**
- Run:
```dash
show ip route
```
This command displays the **routing table**, which shows:
- All networks the router knows
- Which routes are **directly connected**
- Which routes are **static**
