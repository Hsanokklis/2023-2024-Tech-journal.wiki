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









