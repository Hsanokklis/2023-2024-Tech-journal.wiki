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

_WAN should be associated with the first interface and the LAN should be associated with the second interface. To double check & match network interface addresses, first find out the MAC addresses of the FW01’s network interfaces_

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

* **Set interface IP address** 

_The Wan interface represents the outside of my network_ 

_Select 2 to configure Ip addresses_  

![urmo!!!!](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7aa0ea5a-7ff6-4d15-910b-2254f313e85b)

_Here are the steps for setting up the WAN IP address_ 

* Do not use DHCP for the WAN IPv4 address 
* Enter the new WAN IPv4 address: 10.0.17.115/24 (include the CIDR notation)
* Enter your upstream gateway address: 10.0.17.2 (do not include the CIDR notation it says its not a valid IPv4 address)
* We are not using IPv6 or DHCP 
* We are using HTTPS for the GUI so respond no 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dcc224e8-7dd9-4dc3-a0d0-4c8e297bae4c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d66c56e4-dba7-4434-8622-beb8652098cd)

* **Successfully setting the WAN IPv4 address:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dcc48642-01fd-453d-b02f-530706cd3872)

**Configure the LAN IPv4 address** 

* Not doing DHCP 
* LAN Ip address is 10.0.5.2 (but the /24 CIDR notation)

_its the same for every student because the LAN is specific for each student, which means that we are all on separate networks so the IP addresses will not cancel out, whereas for the WAN address we all have to have separate ones since we are all on the same network_

* There is no upstream gateway for the LAN 

_because the firewall is the gateway to get to the other networks_

* NO DHCP 
* No IPv6 configuration 
* Do not enable LAN DHCP server 
* Do not revert to HTTP

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b6085713-1eca-4506-a4c8-17dbecb1f86a)

* Sucessful configuration of both WAN and LAN IP interfaces 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8eba5f5b-feb6-4639-9bc1-d3d68ed96e5b)

***

**Windows 10 - wks01** 

* adjust wks01's network config to be LAN-hannelore.sanokklis on network adapter 1. 

* I went to VM hardware and changed the adapter under edit

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93e0da3d-eb32-4811-9020-0d4a507bc2a1)

* Open up your windows box 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/574155f3-73fe-4c29-bcdd-11ece3f698fe)

* go to file explorer in the box 
* Right click on "this pc"
* Click properties
* Click on "change settings" under "computer, name, domain and workgroup settings" 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b290571b-4c7f-4cff-8eb4-34e77867a77f)

***

### SIDE QUEST

* rename the workstation 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c751754f-f47d-41f4-93b3-8bfa3c8c3079)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8fe0d521-16e4-4fb5-ab72-1aeaf3fb78e8)

**Set up a new local admin account** 

* rename the PC (go to settings and go to view PC name)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1844b341-95e4-4cf9-917c-6264c01e2ae8)

_Once you rename it, it will restart the pc. But don't click on the new account you just made since you have not made yourself admin yet in the Champuser account, so sign into the champuser account and follow the steps below to make the account admin._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/435812df-ca22-4163-8d77-acdfbfac9eb9)


* Open account system settings (type in lusrmgr.msc) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/642b7551-5485-44e5-9a55-1fc0de9e0f5a)

* add a new user 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/003eee56-72fd-4e9a-a66a-b3cd7c04528d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fc330c77-24c1-4102-8ea9-a6d4bc100659)

* Add user to the local administrator Group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cf9438c9-dae7-479c-8533-07ecf463667f)

_You can see here now listed under "Member Of" it says administrator_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9539761-751b-4def-94a4-2826da3f5566)

* check under group to make sure the account was added as an admin 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/afba7231-2274-4c20-bf7c-b8172aef24c1)

* Log out and log in again and you should have admin privileges

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee266bbb-b7f5-4fe6-8a1d-44adb47c2404)

*** 

* To test that you are _actually_ admin go to command line and run it as admin
* Then type "whoami" and "hostname"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/86991052-79d2-41a9-b05f-3cf6c22be66f)

* Go to control panel 
* Go to network and internet 
* Go to network and sharing center 
* Go to connections: ethernet

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bd738859-855e-4d54-9200-33a73b4426d0)

* Go to properties

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bc6f2ef6-dbdd-49c1-bc5b-992178d8daa3)

* Go to IPv4 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93bdf00c-dcb9-4e2f-b223-6965411feb81)

* Configure the IPv4 addresses 

_The default gateway is the IP address of the firewall, and the IP address is the one that I am configuring_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d92d1849-61d2-43b7-8ca3-7b3f706628c3)

***

**fw01 gui configuration**

_The windows 10 system is not connected to the internet. We need to adjust the firewall (fw01) to allow this to happen._

* Navigate to fw01's LAN IP address

TROUBLESHOOTING: The fpsense link was not working for me. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6ed0015b-f266-47ca-9c1a-972871fce6b5)

_I went to the command line and type in ipconfig to see if the IP address and default gateway was actually configured, and they were not there. Then I just went back into the properties for IPv4 properties and saw that what I had configured before did not save for some reason so I just put them in again and redid ipconfig and it worked that time and problem solved!_ 

* **Here are the configured IPv4 addresses!**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/329c37e7-d550-48a3-b2fa-222455534af8)

* Navigate to pfsense link in google and login 

_user: admin and  pw: pfsense_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0c7d75c1-0e39-4ea7-9697-8519f3389f98)

* Logged into pfsense 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/047422a9-2f87-4a31-94d8-9e3593fa7273)

* Change the default password for pfsense 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/77952399-07a7-4000-9fe3-8907a53c45b2)

* Password changed

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/95b8c86a-a505-45c4-be0c-882b65a6ae7d)

* Go to settings ---> General setup 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fdc2edee-65a2-4492-b324-1f8f39016690)

* Configure system settings 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fb1bfa31-864d-4cf6-a1d4-4ad9def13573)

* Configure DNS settings (GOOGLE!)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bc735b55-953a-4e92-bbf6-b05f38480d89)

* **GO TO THE BOTTOM AND SAVE**

***

Time for deliverables! 

### Deliverable 1: 

* Show a screenshot of a successful ping from fw01 to champlain.edu 
* select 8 to get a shell 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6f737d86-4178-4082-9da0-45d420d8a5d2)

TROUBLESHOOTING: The ping isn't working

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/149f764b-cf62-4649-a523-f6ce299890ce)

_I am not actually sure what I did, but I when I exited out of the command line and then went back into it, it actually worked._ 

**Successful ping** 

_There was only one packet sent and received in the successful ping because we used the command -c 1, which means fw01 only sent one packet to champlain.edu._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53f087cb-5456-4a2f-9687-fbadda868f68)


_Press exit to leave the command shell_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1246a03d-23f3-4b0f-b469-b05080be4b0b)

### Deliverable 2: 

**on wks01, figure out how to invoke powershell and provide a screenshot showing the output of the following commands:**

* whoami
* hostname
* ping -n 1 google.com 
* ipconfig

**Go to powershell by typing it in the search bar** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1fe927f2-2740-477c-a1dd-b3cbff0bf636)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cc63cb2e-b77c-4167-bde7-1d53b61a025b)


**type in whoami** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/248d6a67-d271-4e1b-b00f-dc41c6693b0a)

**type in hostname** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3104cc89-36d2-4b02-bc71-d8291cef3a2e)

**type in ping -n 1 google.com**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cf66b709-1e6c-44d8-825b-89ce9c663224)

**type in ipconfig**

_The default gateway is set to the IP of the firewall that we configured._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/24041581-4a67-4346-9d6b-b5d61c4d0bc0)


### Deliverable 3: 

**Show a successful navigation from wks01 to champlain.edu using chrome.**


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fc70db05-75c8-45ca-af68-af36fef44650)


### Deliverable 4: 

**On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3.**

_TROUBLESHOOTING: I when trying to execute the tracert command with only 3 hops I put the commands in the wrong order so it wasn't working. I did tracert champlain.edu -h 3, but the correct order is tracert -h 3 champlain.edu._


_The first hop is to my default gateway (which is the firewall), then it went to Joe's default gateway, and then out into the ether._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/20f5354d-f6da-49f9-b291-8f542a5cc5af)

### Deliverable 5: 

Consider this lab.  What technical terms or steps were you unfamiliar with?  Provide at least 3 examples. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/61603b15-7770-49a9-8946-d05646d373d9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3aacff1b-7c6d-45f1-87be-225f555c7d6d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/030cae1b-f87c-4623-ba3a-c7fb739c1250)


***



























