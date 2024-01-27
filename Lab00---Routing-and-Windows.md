> ### Important Information and Resources:
> 
>  [Lab00 - Routing and Windows Lab Doc](https://drive.google.com/file/d/1M-891bmvR6YHdFUY5qANpaahcr8sRcLW/view?usp=sharing)
> 
> [[SYS-265: Infrastructure Notes]]
> 
> **Reminder:** Every VM has capacity for only one (1) snapshot, which you create so utilize them wisely (convenience vs. risk)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/534554ae-e4ea-4541-b300-f74140e670db)
> 
> **Goal:** build a realistic server environment consisting of a routed network (LAN and
WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

## Configure Virtual Network Settings for `fw01`

* add a new network adapter and set it to the LAN
* WAN MAC address: `00:50:56:a1:14:2f`
* LAN MAC address: `00:50:56:a1:08:52`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9e286d31-4a0f-482e-be3a-95ea267bb550)


## Configure `fw01` OS

> Link to [Lab01-Enviornment Setup](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Lab-01%3A-Environment-Setup) Setup from SYS-255

> 
> * WAN(em0) MAC address: `00:50:56:a1:14:2f`
> * LAN(em1) MAC address: `00:50:56:a1:08:52`
> * We are not using VLANs
> * VMX0/em0 and VMX1/em1 are WAN and LAN respectively
> * Your WAN interface will be set to your assigned IP, while the LAN IP will be set to
10.0.5.2/24
> * Your WAN upstream gateway address is 10.0.17.2
> * We are not using IPv6 on WAN nor LAN
> * We are not using the firewall for DHCP on the LAN








