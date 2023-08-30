![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5a63a56-558b-4f66-afd6-d5d0c4dd3378)


***

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ebce1e7f-a17b-44fe-9691-c1854935fab9)

_This is a visualization of the lab_


_Pfsense is a firewall that we will be using in class and it will provide routing services between a Local Area Network and Wide Area Network in your VSphere environment._


* **Figure out how to modify the settings of your fw01 VM, and make sure that the first network adapter is assigned to WAN and the second assigned to the LAN-yourname**

_I went to the VM  hardware which is nested under summary._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/994a795d-236f-4001-ac8f-2bdc7a67377d)


_To make sure I had my WAN and LAN connected, I went into "edit" in VM hardware. The WAN adapter was already configured and ready to be connected when the VM was turned on._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/815b5570-e41a-476f-9ff9-328cb8186662)


_I had to go into "add device" to create another network adapter for my LAN, and once I did that, I was able to choose the correct LAN named "LAN-hannelore.sanokklis"_ 

![Network Adpater screenshot ](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/28ffee50-0ddc-407b-95d4-5cb7d1b0e872)


_Here are my configured adapters:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29a30326-de55-4a9e-96a5-2bff72132a18)

* **Power on your fw01 VM and Open a VM Console** 

_This is the powered on VM in the web browser_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e27ac63f-70c3-4a91-b719-07d3bed86fc6)


* **Assign Interfaces** 

_ WAN should be associated with the first interface and the LAN should be associated with the second interface. To double check & match network interface addresses, first find out the MAC addresses of the FW01’s network interfaces_

_Here are the adapters with their mac addresses:_ 

* WAN: 00:50:56:a1:b4:c1
* LAN: 00:50:56:a1:33:ce

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53d86171-45d9-4140-8214-aa9ed9290cc8)

_To reassign network interfaces, select 1:_

![wanlan](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/797fcde7-d7e3-42ad-afa0-ea52382e1d87)

_Here are the interfaces with their MAC addresses. The VLANs do not need to be set up._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/05241ab7-88b7-4fe8-826e-aef2dfd33953)

_WAN is set as em0 and LAN is set as em1_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b06aa4f0-af6b-4a4b-8d10-d2654c7e77c1)









