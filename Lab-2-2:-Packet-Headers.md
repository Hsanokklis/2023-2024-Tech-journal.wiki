### Objective: In this lab, students will observe the headers added by various layers of the OSI Model.

*** 

**open the packet capture tcipg.pcapng** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/72d8d5d4-d336-4bd1-b132-2019aca8eedb)

_we are mostly going to be looking at raw bytes of the packets_ 

**Click on the "Ethernet II" line in the middle Wireshark window** 

* How many bytes are included in the header? 

14 bytes

* Which bytes represent the destination MAC? Which bytes represent the source MAC? 

Destination: Bytes 1-6 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8d0e7535-1a2d-4175-8cd4-59fa29966620)

Source: bytes 7-12

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b89e107-6039-4102-95fc-7ba45623b4b4)

**Click on the Internet Protocol Version 4 header in the middle window**

* How many bytes are included in this header? 

20 bytes

* Why is the packets Ethernet header the first bytes we see in the packet? 

They are the first bytes we see in the packet because they are the source and destination address for the packet. If those bytes were not first, then the packet would not know where it was suppose to go. 

**Open the packet capture switch.ping.pcapng 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/58967ce8-42a2-4470-8112-39aec3ca9d0e)

* How many bytes are included in the Ethernet header of the ARP response packet (the second one in the capture)?
 
 14 bytes

* How many are included in the Ethernet footer of this packet? 

18 bytes

* Why is there a footer/padding included in the response packet? 

There is padding so that the packet meets the minimum bytes for a response packet which is 64 bytes. 

https://www.practicalnetworking.net/series/arp/traditional-arp/















