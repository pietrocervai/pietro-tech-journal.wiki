In this lab we're using VLAN in networks

This is the network topology used, you can download it on canvas on do it on your own
<img width="1066" height="782" alt="image" src="https://github.com/user-attachments/assets/0973114b-2d15-437c-8269-0c6f258cbd55" />

## Configring the switches
1. Tap the first switch
2. Go on config > VLAN
3. Add the VLAN Support giving a number and a name
    - In our case we added:
    - VLAN Number: `10` Name: `ENG`
    - VLAN Number: `20` Name: `MKT`
    - VLAN Number: `30` Name: `ACT`
4. Go on the GigabitEthernet
5. Switch to trunk mode
    - Add all the VLANs
6. Repeat step 4 & 5 based on how many witches are connected to it and how many GigabitEthernet ports you're using

### Do this for every switch
## Connect Devices
1. Assign an IP and default gateway on each pc
    - Remember, each VLAN it's is own network, so even if they are connected to a different switch they're consider in the same network, so the default gateway is the same and the network IP too

### Our case:
- ENG network is 192.168.10.0/24 and the default gateway will be 192.168.10.1
- MKT network is 192.168.20.0/24 and the default gateway will be 192.168.20.1
- ACT network is 192.168.30.0/24 and the default gateway will be 192.168.30.1

2. Connect the PCs to the switches
    - Use the same Port you used for the VLANs!!
3. Connect the switches using a Crossover Cable

## Test if everything work
Try pinging each computer inside their VLAN
you can only ping computer on the same VLAN
  
