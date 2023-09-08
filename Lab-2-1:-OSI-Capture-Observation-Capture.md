### Objective: In this lab, students will observe traffic in a simple LAN

**Goals:**

* Understand the role of MAC addresses in LAN communication
* Observe ARP communication
* Introduce basic features of Wireshark and traffic analysis

***

### **Observe a simple capture (in wireshark) - Ping the default gateway** 

**Capture a ping to the default gateway** 

* Default gateway is 192.168.3.250 on my workstation

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a31b3622-bb72-4485-93d1-dc781061c854)

* successful ping to the default gateway 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/037964cd-3bbe-4165-a715-6af33dd194af)

* ICMP filtering in Wireshark

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1062d256-a531-48b0-9178-91e95f1fcc35)

**Source(my workstation):

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7c93a3e7-8b25-4d89-aaac-c7dc0aa92226)

* IP address ---> 192.168.3.117
* MAC address ---> 48:21:0b:33:5e:44

* Destination(default gateway):

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/19d017f7-a5f8-4416-ac04-2eba97122977)
 
* IP address ---> 192.168.3.250
* MAC address ---> d0:81:c5:23:bd:80

**Answer Questions** 

**What is the MAC address of your workstation's NIC?**

* 48:21:0b:33:5e:44

**What is the MAC address of the Default gateway router interface (NIC)** 

* d0:81:c5:23:bd:80


### Observe a simple capture - Ping outside LAN IP address 

* Ping the IP address 34.174.229.22

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d16abe02-758f-437a-8356-54aeec672b46)

**Source MAC address**
* 48:21;0b:33:5e:44

**Destination address**
* d0:81:c5:23:bd:80

**Ping your neighbors IP Address (192.168.3.116)** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b0e94bb2-b2c3-42e3-8ced-7bbc17e6596a)

* Source MAC address: 48:21:0b:33:5e:44

* Destination MAC address: 48:21:0b:33:57:99

**Answer Question: What is the MAC address of your neighbors PC?** 

* 48:21:0b:33:57:99

### Review the packet headers and relate to the OSI reference model 

**Inspect an ICMP Echo (Ping request packet) in Wireshark** 

_The middle pane should show 4 headings_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/20236071-6436-4674-9c36-d58a0b5592db)

* _Frame n: This provides general info on the packet_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/97cf910f-7ee4-418d-8866-1aaced8257ea)

* _Ethernet: This contains the decode of the bits in the ethernet Header (layer 2)_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/586a421c-5768-4861-9de2-72801a082731)

* _Internet Protocol Version 4: Contains the decode of the IP v4 Header (layer 3)_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/df1eec69-23a6-45aa-9bda-1c973399451b)

* _Internet Control Message Protocol: Contains the decode of the ICMP Header_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5c9fbad8-a338-4e2d-a0b2-9935277d1160)

### Answer these questions:

**Identify the field in the Ethernet header that indicates the next layer's header**

* Type: IPv4

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9381756-50e5-4f70-832d-2d8559f588fe)


**Identify the field in the IPv4 header that indicates the next layer's header** 

* Protocol: ICMP 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7239b7d8-d855-4e3f-a1aa-5d316028bbc1)


**Look at the very first 6 bytes in the packet - what is the purpose/role of those bytes?**

The first 6 bytes contain the source and destination address for the packet. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4eb93da8-ad24-48a5-9893-96c6f767cd06)


























