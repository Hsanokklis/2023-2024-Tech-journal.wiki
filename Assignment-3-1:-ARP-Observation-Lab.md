### Objective: Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate

**Goals:** 

* Understand how ARP is used between between hosts on a LAN 
* Recognize the basic flow of ARP 
* Identify the role of broadcasts with ARP 

### Capture and Analyze an ARP Request 

** Open the terminal and run ip route** 

* The default gateway is at 192.168.3.250 

* The Ip address of the Kali VM is 192.168.3.29

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dc88c636-0335-4b4f-aa1f-2267ff78f2c7)

**Clear the ARP cache with this command** 

* sudo ip neigh flush all 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee676e0d-adf4-43a5-abaf-cb8e0287446c)

**Open Wireshark in Kali and ping 192.168.3.100** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/365e06f3-e7eb-4802-8062-752f0d8506a0)

### Analyze the ARP packet capture 

**Q1: Find the ARP broadcast that your computer used to find the Instructor's MAC address**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6c771064-93e1-4647-ad63-673c429183c7)

_Who has 192.168.3.100? Tell 192.168.3. 29_

_here is the ARP response_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/90b4a380-b32b-48e0-89e1-6e7e4b819210)

**What is the source MAC address?**

* 00:0c:29:4f:f3:42

**What is the destination MAC address?**

* ff:ff:ff:ff:ff:ff (the broadcast address) 

_The broadcast address is used to find the MAC of the device. Its asking who has this MAC?_ 


**Q2: Find the ARP reply from the instructor's workstation back to your computer.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/beb2758c-33aa-44f6-a66f-cf3cab6caa10)

_Who has 192.168.3.29? Tell 192.168.3.100_

**What is the source MAC address?**

**What is the destination MAC address?**








