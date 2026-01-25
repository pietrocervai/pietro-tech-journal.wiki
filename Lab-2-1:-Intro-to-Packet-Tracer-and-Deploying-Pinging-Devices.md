# Lab Objective
The objective of this lab was to create a simple network by deploying computers and switches, then connecting them with cables.  
In the second part, we verified the connections between devices by pinging them.

## Basic Functions to Make the Lab Work

### Deploying Devices
- On the bottom left of the screen, select the **category** of devices and the **subcategory**.  
- After selecting, the specific devices will appear in the box next to it.  

### Attaching Cables
- Once all devices are deployed, start connecting them with cables:  
  - **PC to Switch:** Use a **Copper Straight-Through** cable and select the connection type (we used **FastEthernet**).  
  - **Switch to Switch:** Use a **Copper Cross-Over** cable and select the connection type (we used **Gigabit**).  
- If the cables show **green dots**, the connections are successful.

### Pinging
To ensure devices can communicate, configure each PC with an IP address:  

1. Click on the PC.  
2. In the window, select the **Config** tab.  
3. Click on **FastEthernet0** (or the connection you chose earlier).  
4. Enter an IP address:  
   - Example: `192.168.3.100`  
   - For the second PC: `192.168.3.200`  
5. Repeat for all other computers.

To test the connection:  
- Go to the first PC, open the **Desktop** tab, then select **Command Prompt**.  
- Run: `ping 192.168.3.200`
- If it sends 4 packets successfully, the connection works!

## Basic Commands

- **ping**: Checks if another device on the network is reachable.  
- Usage: `ping [IP address]`  
- Example: `ping 192.168.3.200`  
- Sends small packets to test connectivity and response time.

## Questions
- How do you deploy workstations and switches in Packet Tracer?
  - By selecting the category and subcategory in the bottom left box. After that, you can select the specific device in the box next to it. 
- How do connect these devices with cables?  
  - By selecting the cable you want and then the two devices you need to connect. You will then have to select a specific connection type.
- How do you access the command-line terminal on a Packet Tracer PC?      
  - Click the PC, then in the window open the **Desktop** tab, and select **Command Prompt**.
