In this lab we created a simple network, where we are going to see the address table of the switch, and the ARP table of the computers.

This is network we created:
<img width="590" height="338" alt="image" src="https://github.com/user-attachments/assets/f8fea75c-8953-4489-9196-ac6224955fba" />
I won't give you the instructions for every set up step because you can find it on another lab page.

## Address table of the switch
To check the address table of the switch you just need to go on the `CLI` of the switch and get into the admin mode,
### How to veryfy if you are in the admin mode
- Admin Mode
  - `Switch#`
- Normal Mode
  - `Switch>`
  - Type `enable` to get into the admin mode
- Config Mode
  - `Switch (config)#`
  - Type `exit` to get back to the basic mode for admin
### Address table
To see the address table type:
```dash
show mac-address-table
```
Now you can review the Mac addresses and ports
This is an example of a table:  
<img width="237" height="117" alt="image" src="https://github.com/user-attachments/assets/02500679-0ab1-48fd-bd46-7e391c9b8090" />

## ARP table
To see the arp table on a pc, open the Command prompt and run this command:
```dash
arp -a
```
This is an example of a table:
<img width="286" height="65" alt="image" src="https://github.com/user-attachments/assets/810773e1-a006-42ea-aeca-d17f120c6f9c" />

