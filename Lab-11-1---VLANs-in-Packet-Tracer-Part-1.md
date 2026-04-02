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
