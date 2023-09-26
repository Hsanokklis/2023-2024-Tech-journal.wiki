## RIPv2 Field Research

### What is RIP (Routing Information Protocol? 

_RIP defines how routers should share information when moving traffic among an interconnected group of local area networks._ 

> RIP uses a distance vector Algorithm to decide which path a packet should be put on in order to get to its destination. 
> 
> Each RIP router maintains a routing tables with a list of all the destination the router knows about/can reach 
> 
> Routers broadcast their entire routing table to their closest neighbors every 30 seconds. 
> * Neighbors are other routers connected directly(on the same network segment as the broadcasting router)
> * The neighbors then pass it to their neighbors until all the routers in the network have the same knowledge of routing paths. 

**Shared knowledge is known as convergence** 

> If a router receives an update that there is a **shorter** path for a packet to take to get to a certain destination, it will update its routing table with that new route. 
> 
> If a router receives an update that there is a new **longer** path for a packet, it will wait for a **hold-down** period to see if there are anymore updates with shorter paths. If not then it will update the table with the longer path once it is deemed stable. 
> 
> If a router/network crashes this is discovered because it will stop broadcasting its routing table. 
> * If the router is unresponsive for 6 update cycles/180 seconds the other RIP routers will drop the router from its routing table. 


### The difference between RIPv1 and RIPv2

**RIPv1**

* A classful routing protocol 
* Subnet masks are not included in routing updates
*  Broadcasts the routing table to the address 255.255.255.255 

**RIPv2**

* A classless routing protocol 
* Subnet masks are included in routing updates
* Mulitcasts entire routing table to all adjacent routers 

> It will cast the routing table at the address 224.0.0.9.

### Types of casts 

_The term **cast** refers to data(a stream of packets) that is being transmitted to a recipient from the sender with some sort of communication channel._

**Unicast** 

_This is a type of data transfer that is best used when there is a single sender and a single recipient. This can also be known as a one-to-one transmission and is the most common form of data transfer over networks._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cee885bd-b8bb-4e9c-b0f0-3f7b32fd1857)


**Broadcast** 

_Broadcasting transfers(**one-to-all**) are split into 2 different categories:_ 

> **Limited Broadcasting**
> 
> Used for sending a stream of packets to all the devices over your network. 
> 
> It will do this by attaching the Limited Broadcasting Address(255.255.255.255) to the destination address of the packet header 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cfc8c7f8-f8bc-4c9a-bc46-2b47d63f3ecb)


> **Direct Broadcasting**
> 
> This is best used when a device in one network wants to transfer a packet stream to all the other devices in **another** network. 
>
> This is done with the Direct Broadcast Address by translating all the host ID bits of the destination address to 1, in the packet header.
> 
> This type of broadcasting is mainly used for television and audio distribution. 
>
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/259f1b38-066d-4dfd-bf29-a73e8d04e3fe)

**Multicast** 

_On a broadcast network, only certain designated receivers will receive the data transmission_ 

> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1af79860-07b3-42df-90f4-15489c999d57)
> 
> _The router will determine if hosts have been configured to receive multicast packets using the IGMP protocol (Internet Group Management Protocol)_ 

**Visualization of Cast Types** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4243cd26-d24a-4843-b10b-e2b264c03f56)

**Benefits and Downsides to each Cast types** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fb89340e-52cc-49d9-be2f-7e944d724491)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bc7366a7-177b-4a7f-99d7-e36f3e500004)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/171446c8-34c6-4e07-b87b-6cfb9565dab2)

### Classful vs Classless Routing Protocols

**Classful Routing** 

_Classful routing **DOES NOT** send the subnet masks with their updates. Classful routing uses the class of an IP address to make routing decisions._ 

> The Router will assume the natural mask for an IP address within its class as in: 
> * A ---> /8 
> * B ---> /16 
> * C ---> /24 
> 
> Older routing protocols use classful routing such as 
> * RIPv1 
> * IGRP 


**Classless routing**

_Classless routing **DOES** send the subnet masks with their updates. Its called "classless routing" because routing decisions are not tied to the class of the IP address (A,B,C). They are based on any portion of the 32-bit IP address specified in the mask._ 

> Newer routing protocols use classless routing such as 
> * RIPv2 
> EIGRP 
> OSPF 

_Sources Used for Research:_

* _https://www.geeksforgeeks.org/difference-between-unicast-broadcast-and-multicast-in-computer-network/_

* _https://community.cisco.com/t5/networking-knowledge-base/ripv2-routing-information-protocol/ta-p/3117425_

* _https://orhanergun.net/multicast-vs-broadcast#:~:text=Multicast%20vs%20Broadcast%3A%20Main%20Differences&text=In%20a%20broadcast%20network%2C%20all,receivers%20will%20receive%20the%20transmission._

* _https://www.oreilly.com/library/view/ip-routing/0596002750/ch05s04.html_

* _https://www.techtarget.com/searchnetworking/definition/Routing-Information-Protocol#:~:text=RIP%20uses%20a%20distance%20vector,closest%20neighbors%20every%2030%20seconds._

## Deliverables

**RIPv2 Packet Header** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/56a2b46c-b1e2-41fb-95eb-f81c6a5d4daa)


**1. The job of any routing protocol is to provide a mechanism for exchanging information about routes so routers can keep their routing tables up-to-date. Describe in your own words (a few sentences and/or detailed bullet points) the mechanism RIP uses so that routers in a network can build their routing table. (2 Points)**

_RIP or routing information protocol defines how data should best be transmission via routers on a Local area network. To do this routers configured with RIP broadcast what is know as a **routing table**(a list of all destinations the router knows how to reach) every 30 seconds to their closest neighbor router(closest means directly connected). The neighbor will then broadcast its routing table to its neighbors and so on a so forth, until all the routers configured with RIP on the network know about each other and about which paths they are able to send and receive data packets on._ 

>_Source Used:_ 
>
>* _https://www.techtarget.com/searchnetworking/definition/Routing-Information-Protocol#:~:text=RIP%20uses%20a%20distance%20vector,closest%20neighbors%20every%2030%20seconds._

**1. Describe in your own words, how RIP uses the Route Distance Metric (1 Point)**

_RIP uses the hop count to find the best possible route to a host or network. This will determine how many routers a date packet will have to go through to reach its final destination. The maximum hop count is 15, if a network has a hop count of more then 15, it is considered to be unreachable._

>_ Sources uses:_ 
>
>* _https://www.ibm.com/docs/en/zos/2.2.0?topic=omproute-routing-information-protocol_  
>
>* _https://www.sciencedirect.com/topics/computer-science/maximum-hop-count#:~:text=RIP%20has%20a%20hop%20count,before%20arriving%20at%20its%20destination._

1. Describe in your own words (a few sentences or detailed bullet points) the limitations of RIP on a larger network (2 Points)

* Hop Count 

_Since RIP does not support a hop count of more then 15 within the same network, it might take longer for a packet to be transmitted as it might take more time for the routers to figure out the shortest path to deliver the packet, or if they even can deliver it all all_ 

> _Source Used:_ 
> 
> * _https://www.sciencedirect.com/topics/computer-science/routing-information-protocol#:~:text=Limitations%20of%20RIP%2D1%20include%20the%20following%3A&text=RIP%20cannot%20support%20an%20internal,the%20way%20to%20its%20destination.&text=RIP%20cannot%20support%20variable%2Dlength%20subnet%20masking._







