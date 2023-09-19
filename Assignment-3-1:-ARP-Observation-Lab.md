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

_Who has 192.168.3.100? Tell 192.168.3.29_

_here is the ARP response_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/90b4a380-b32b-48e0-89e1-6e7e4b819210)

**What is the source MAC address?**

* 00:0c:29:4f:f3:42

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/31766b0f-e780-431c-8d49-c20d0808b2e2)

**What is the destination MAC address?**

* ff:ff:ff:ff:ff:ff (the broadcast address) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/52e910fc-d41e-42c2-b409-d3dac9cfdf51)

_The broadcast address is used to find the MAC of the device. Its asking who has this MAC?_ 

**Q2: Find the ARP reply from the instructor's workstation back to your computer.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/beb2758c-33aa-44f6-a66f-cf3cab6caa10)

_Who has 192.168.3.29? Tell 192.168.3.100_

_here is the ARP response_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/70a48803-d7d7-4b92-af5b-1741f46cad3c)

**What is the source MAC address?**

* 48:21:0b:33:74:f7

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4b0d9964-32c3-4842-8d59-6123af296ee6)

**What is the destination MAC address?**

* 00:0c:29:4f:f3:42 (my MAC address)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bff35fa2-84b9-4d7f-8b80-b8f97e8b573c)

**Q3: What is the message sent in the ARP Request?** 

* Who has 192.168.3.100? Tell 192.168.3.29

**What is the message sent in the ARP Reply?**

* 192.168.3.100 is at 48:21:0b:33:74:f7

### Clear the ARP cache and ping Google's Public DNS server 8.8.8.8 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c4993ee7-fd14-4ee4-9d10-676d61c1044f)

**What do you see in the ARP request and reply? Can you explain what happened? If there is no arp request/reply try again, but start Wireshark before flushing the cache.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fadac1e1-e564-4422-84cb-ac3b3ce5472a)

* The ARP request is being sent to the default gateway since we are not able to see the MAC address of Googles DNS server since it is not on our network. The reply sends back the MAC address of the default gateway. 
















