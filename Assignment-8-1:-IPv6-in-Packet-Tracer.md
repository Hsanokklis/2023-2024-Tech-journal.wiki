### Objectives 

Implement basic IPv6 configuration for 2 networks 

**Goals:** 

* Observe the use of Link-Local Addresses with IPv6
* Basic configuration of a router to support IPv6 

**Lab:**

For this lab, you will watch a 2-part video to configure IPv6 for 2 networks in Packet Tracer.  You will use a Packet Tracer Starter File and configure the network by following along with the steps in the videos. 

1. Open up NET 215 Assignment 7-1 starter file in packet tracer and follow the steps in [Video One](https://www.youtube.com/watch?v=FVf-GvUVm5U&ab_channel=danscourses) and [Video Two](https://www.youtube.com/watch?v=Y3z-eK1jczc&ab_channel=danscourses)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b833dc04-c1a1-479a-b1a8-9e217edd6aa5)

## Video One Step by Step 

* Go to the router and open CLI 
  - type in `enable` 
  - type in `conf t` to get into global configuration mode
  - type `ipv6 unicast-routing` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/379b7ca6-cdb6-4797-98a4-b2b0258a7ecd)

> Doing this enables IPv6 routing on the router. IPv6 is disabled by default so it must be enabled. 

* Configure the router interfaces 

`g0/0`
  - type `int g0/0` 
  - type `ipv6 address FE80::1 link-local` 
  - type `no shut` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b104ed4a-baec-451e-8503-dd9d372254dd)

`g0/1`
  - type `int g0/1` 
  - type `ipv6 address FE80::1 link-local` 
  - type `no shut` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9ff5e000-5403-461d-8d45-33bd2a6c0760)

> The link-local addresses can be the same on both interfaces because its only being used locally so it does not need to distinguish between different networks. 
> 
> Link local addresses are also only used on local networks, they are not routable

**SUBMIT: Screenshot of PC1 command prompt successfully pinging the router on FE80::1** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1e9a67ff-b6c2-4515-b003-3fec716c881b)

### Video Two Step by Step 



















