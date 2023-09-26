**Objective: Identify the need for routing protocols and their role in internetworks with multiple routers.** 

**Goals:** 

* Observe the need and purpose and routing protocols 
* Extend the switched network from the previous lab to include a second router 
* Configure RIP to support route propagation for non-directly connected networks. 

### Set up

* Set up 2 PCs 

> PC5 
> * IP address: 30.30.30.105 
> * default gateway: 30.30.30.1
> * netmask: 255.255.255.0

> PC6
> * IP address: 30.30.30.106
> * default gateway: 30.30.30.1
> * netmask: 255.255.255.0

**Set up a 2950-24 switch** 

**Set up a 1841 router**

> IP address on FA0/0 is 30.30.30.1 
> * This will be the default gateway for the LAN 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/08e0bfec-a093-4c48-b740-29889e689a2d)

_Fully configured 30.30.30.0/24 network_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/107ad807-023b-4232-b93b-83314ef7bb20)

_PC5 and PC6 can both ping each other and the router_ 

### Preparing to connect the 2 Routers - Save Configuration

_The routers will be connected via serial cables_

**Save the current configuration on the routers** 

> * Go to CLI and get to router#
> * Type **copy start run** 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12313316-9ec4-407f-9026-3495f9920748)
> 
> This saves the running configuration (recent changes) to the startup configuration- so the changes will persist after a reboot

_TROUBLESHOOTING: to get to router# from Router> you type **enable**_ 

**Add serial ports to the routers** 

1. Select Physical tab on the router
1. Power the router off 
1. Drag the WIC-1T interface card into 
1. turn power back on 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cd4eb1ca-f309-4bef-a596-ecdaa7f35eb7)

_the slot is on the left_

### Connecting the Routers

**Connect the Routers via Serial cable** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d82bde26-db6c-44a5-8742-eaf263fb6b3b)

**Configure the serial connection** 

_they are configured with a subnetmask of /30 because that allows for 2 devices which is all we have._ 

> Router0 
> * IP ---> 1.1.1.1
> * Subnet ---> 255.255.255.252

> Router1
> * IP ---> 1.1.1.2
> * Subnet ---> 255.255.255.252
> 
>![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/289e6b0e-8471-4282-9479-8927f8c0c863)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d3b13446-1886-4000-86c6-fc05c43d6d47)

_The fully set up  network_ 

### Testing Communication

**PC0 to PC4 should be able to ping one another**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eba2e015-b5f2-47ba-913e-c899098c09d9)

**PC5 and PC6 should be able to ping one another**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/17d71dc7-3255-4e01-9ae6-014f560dd81a)

**PC0-4 should not be able to ping PC5-6**

**Go to Router0 CLI and from the Router# type show ip route**

* SUBMIT (1 Point): Record the networks showing up in Router 0's routing table (either via text or screenshot)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ff5d623d-f42f-4af8-817f-aa389c1b1008)

_The routes are the networks directly connected and Router0 does not know about the 30.30.30.0 network_ 

SUBMIT (1 Point): Record the networks showing up in Router 1's routing table (either via text or screenshot)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c04ea968-a188-4316-a543-b51192ed4acb)


### Need for Routing Protocols

_In order for all PCs to be able to communicate, the 2 routers need to be able to communicate their routing information to each other.  They can then build their routing tables so packets can be directed to the proper interface._

_We will use the Routing Information Protocol (RIP). With RIP, the routers will broadcast their routing tables so that neighboring routers can learn about other networks_ 

**Go to Router0** 

_Add the 1.1.1.0, 10.10.10.0 and 20.20.20.0 network_ 

**![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6422f690-9ead-4667-aaf7-1c28ba169d7a)**



**Go to Router1** 

_Add the 30.30.30.0 and 1.1.1.0 networks_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1bd6e448-e255-414a-a9f0-96c08671dc36)

* save the configuration with **copy run start** on both routers

### Validate Routing Tables and RIP

**SUBMIT (1 Point) Screenshot of routing table (show ip route) on Router 0 showing all of the networks listed**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9b5f689f-2b06-43b6-937a-3d44b0bc4f09)

**SUBMIT (1 Point) Screenshot of routing table on Router 1 showing all of the networks listed**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5d00825-e0ff-4b27-bdad-66ab28e111e3)

**SUBMIT (1 Point) Successful ping between PC0 and PC6**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/23b70eba-3802-4956-8e63-8e3515e5b0a3)

**Switch to Simulation Mode (stopwatch icon in lower right)**

* Start a capture 

* find a RIP packet from Router0 to Router1

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f945c5ba-2fa6-4d8e-aa42-d7e4ddfc74e9)

* Click the colored box to see the packet details 

**Submit (1 Point) Screenshot of the Inbound PDU Details**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9324d471-8227-4c6c-a286-83e2665b91cc)

**Submit (1 Point): Answer the following question: What is the Destination IP address (IP Header) of that packet?  What does that IP indicate?**

* Destination IP address of the packet ---> 255.255.255.255

_This indicates that its broadcasting to all the networks_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e3169c32-39fc-4bf0-951d-d0ccf4c91363)

**Submit (1 Point): Answer the following question: What network information is included in the "Rip Route Packet" section? Why is that information included?**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae991011-7693-48d1-a410-d09293cfd60d)

_The Rip Route Packet contains information about the packet that is being sent_ 
























