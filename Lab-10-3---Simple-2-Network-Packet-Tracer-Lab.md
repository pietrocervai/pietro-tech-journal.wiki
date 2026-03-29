

In this lab we're observing the network trafic in packet tracer and how to save a router config

## Topology used in this lab
<img width="526" height="379" alt="image" src="https://github.com/user-attachments/assets/9313c020-541c-4e9f-996a-0c082faedd78" />

This is the network setup, I won't cover how to configure everything because you can go in [this](https://github.com/pietrocervai/pietro-tech-journal/wiki/Lab-5-1---Routing-Lab) lab and follow the instruction there

## How to check the network trafic
### On the laptop
1. Desktop tab
2. Web Browser
3. Type the IP of the device on the other network
    - In my case `192.168.1.10`
4. Click go

### Open the simulation mode
1. Forward until you see an HTTP packet
2. Open it
    - Inside you can find Source/Destination MAC, Source/Destination IP Address

## Saving router config
### On the router
1. Config Tab
2. Global setting
3. NVRAM > Save
Now, if you turn off the router and turn it back on, you can see that the Interface IP's are still there
You can check by typing
```dash
show ip int brief
```
