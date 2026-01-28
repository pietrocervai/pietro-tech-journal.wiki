## Summary of the lab
In this lab we understanded the role of MAC addresses in LAN communication, and we had an introduction on the basic features of Wireshark.

## how to ping the default gateway
On the command prompt run `ipconfig /all`
you will get the IP address of the default gateway of the Ethernet adapter
Now start a capture on Wireshark
In the command prompt run `ping (here you need the IP address of gateway)`
When the ping ends stop the capture on wireshark

If you want to find the MAC addresses on wire shark you need to filter the results so you onely see the ping packets
Click on the window of the filter, and write `ICMP`

Clicking on the packets you'll see:
ICMP Ping Request
Source:
Destination:


ICMP Ping Response Packet
Source:
Destination

##Hot to ping an outside LAN IP addresses
It's the same process of beofee, but in the command prompt instead of the gateway address you'll write a link or the IP of a website