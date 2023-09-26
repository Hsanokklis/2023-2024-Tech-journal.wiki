### Objective: Review the role of routers in networking and configure a simple routed network 

**Goals:** 

* Gain more experience with switching and routing technology and Packet Tracer 


### Set up

1. **Check the network addresses on the PC's from 10.10.100.X and make sure that 10.10.10.1 is set as the gateway.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b44ff42d-7064-458d-a612-691bff19bda0)

_I set the default gateway for all 4 computers to be 10.10.10.1_

1. **Add a Cisco 2950-24 switch** 

1. **Add a new generic PC4 (with the same mask and gateways as the other PCs** 

1. **Connect the 2 switches with a _crossover cable_ using port _Fa0/1_ on both switches** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e249a256-5cbb-44c4-90d7-7ae9da35d1b6)

_Fully set up network_
 
> * The Ip address for PC4 is 10.0.0.4 
> * The network mask is 255.255.255.0  
> * The default gateway is 10.0.0.1

**Ensure that all PCs can successfully ping one another before moving on**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/db922178-c703-4696-b77c-751aff19bb30)

_I tested the pings between all the PCs and they were all successful_ 

### Creating a second network 

Create a separate network using a different address (20.20.20.0/24) 

1. **Change the IP configuration of PC4 with the following info 
 
> IP: 20.20.20.104 
> 
> Netmask: 255.255.255.0
>
>![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/088a3203-4a94-4c3c-b512-b851e800222e)
>
> Gateway: 20.20.20.1 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fca782ca-3ffb-401b-846b-d81dc1009055)
> 
>

 ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1aa3a8cb-cbef-4538-822d-79bd3159bf34)

_Both 10.0.0.0/24 and 20.20.20.0/24 networks are configured but they cannot ping each other because switches operate using MAC addresses. In order for these 2 networks to communicate, a router needs to connect them because it operates at the layer 3 of the OSI model and sends packets where they are addressed to_ 

1. Insert a 1841 router between the switches 

1. Connect them with straight through cables(and remove the crossover cable AND MAKE SURE the ports are turned on in the router config) 

1. Configure the router so that the ethernet Ip address/subnet masks match the networks they are connected to

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/55855e05-a4ea-478c-ab13-ee97490c82b3)

_configured network with a router_

### Commands 

**Open CLI on the router**  

> you need to be at the **router#** prompt
> 
> If the prompt is **router(conf)#** type **exit** or if at **router(conf-if)#** type **exit** twice until you return to the **router#**

* Type in **show ip route** 

_the bottom 2 rows with the C in front represent the current routes, the C means that the networks are DIRECTLY CONNECTED to the router_ 

## Deliverable 

**Submit a screenshot of the "show ip route" command with the current routes**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a2efa105-10f5-416d-a8dc-e39cbcf67e34)































