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
 














