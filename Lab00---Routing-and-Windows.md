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

### **Select Option 1 to assign interfaces** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/791122a0-6f77-4ffe-a4ef-d2c592a177c4)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a94a7c4-8ffb-4faa-8773-76181a94648a)

### **Select Option 2 to Assign interface IP addresses** 

**`WAN`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a3feb30b-9bc3-4b07-a9e0-a1f4066c7045)

**`LAN`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5f1ba74-eb2a-46e3-a393-b54c804ac047)

**`Complete Assignments`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9ba96ceb-5a14-4a18-a8e6-eb4d8fa41aae)

> We are going to finish configuration in the workstation 

## Configure Virtual Network Settings for `wks01`

### **Switch Network adapter to LAN** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/db22221f-1880-48de-976c-4016784a4bbe)

## Configure `wks01` OS

> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c19493d3-5c1c-4cc5-8633-d4d2af01bba8)
> 
> **Go through the normal configuration steps:**
> * During 1st boot, the setup asks to “Connect Now to Save Time Later” > Select No
> * Username: yourname (you may need to add a new local administrative user)
> * Adjust your privacy settings by turning everything off when prompted
> * Give wks01 a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway
and DNS of 10.0.5.2 (your fw01 LAN interface).
> * Give your system a hostname of wks01-yourname.

### **Rename the PC** 
* `settings` 
* `View PC name` 
* `Rename your PC`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/846bc738-7d02-4be2-97dc-59312a35f95f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cd2cbf2d-4941-4578-9a4e-e8a1fda7bb41)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bb33da2d-caa7-42b4-93bb-a1607702738b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/883dba54-a096-4bc0-aef3-1c3924ef24f6)

### **Make a local admin user**

> Link to [instructions](https://drive.google.com/file/d/1et3kZwT2NgcCHZELpMZvRSLGCbkB_arC/view?usp=drive_link)

**`open lusrmgr.msc`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/031e10fb-e9c0-41ee-a100-42378d201fe8)

**`create new local admin "hannelore-loc"`**
* `users` 
* `new user`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3a0a6b39-6f16-4ec7-a3c8-574430a6bd4b)

**`Add your user to the local administrator's group`**
* `click on user` 
* `member of` 
* `add` 
* `WKS01-HANNELORE\ADMINISTATORS`
* `Log out and back in w/ new local admin!`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/56eba1a3-6b3b-47d8-9095-b0266954b078)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb4e7ae8-0a2d-4112-be73-6ac6a6d49e51)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8a1c970d-5729-42be-9193-525512c69d39)

### Configure `wks01-hannelore` static IP address 
* `Ethernet` 
* `change adapter options` 
* `Ethernet 0` 
* `Properties` 
* `IPv4` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a38d0ad7-62ca-49ab-8f6a-a3945e2f535a)

## Configure PfSense via wks01-hannelore browser
* `go to browser` 
* `type in https://10.0.5.2` to get the pfsense page
* `sign in as admin` (pw: pfsense)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/38747311-8e20-4908-8f78-99c4f35aa353)

* `change the default password in users` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c2a4c3b2-e95a-4617-a4ad-4f2c29d66160)

* `go to system --> general setup` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8765985f-818d-4ad3-92d7-113324d93c38)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a406a15e-295e-45b8-9eec-f42a70fc0ec0)

## AD01 - Server Core

> Link to [instruction help ](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Lab-02%3A-DNS---ADDS-Role)

* `Set network adapter to LAN` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c6c56d61-501c-4326-8c5e-5b7e3728692e)

### Change the Password on the `ad01`

### Configure the Network settings 
* `sconfig` 
* `press 2 for computer name` 
* `press 8 for network settings` 

> * IP: 10.0.5.5
> * Netmask: 255.255.255.0
> * Gateway: 10.0.5.2
> * Preferred DNS: 10.0.5.2
> * Computer Name: ad01-yourname
> * Manual Windows Update

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f2abfb2b-a080-477d-bb96-2efdb2122be6)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7d2d2b92-067e-45fc-87db-71bfbc29c707)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5027a81-8170-4e65-af37-074f7b0ba31c)

### Installing AD on Server Core

> In previous courses, you have relied on the GUI to install AD. This time, we will use powershell.
 
**`Go to powershell from cmd`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9472aada-e33d-4655-86e1-34423bca1d5c)
 
**`Install-WindowsFeature AD-Domain-Services -InlcudeMangementTools`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8fb8cfed-fa3b-43d5-ac81-c0c4d89c736e)

**`Install Forest`** 
* `Install-ADDSForest -DomainName hannelore.local` 
* `PW: 4Hannelore`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f93b783-21e2-4273-97ca-34437e4dece0)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e7fd1cf-8321-4370-b03a-f4ba12a1451b)

**`After the reboot`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2440a9fa-42c4-418f-ae34-74863596cdb9)

> Notes for later: 
> * I attempted to make a named Domain Controller on the `ad01-hannelore` but I think the account below is just a local account. The reason I needed a Admin domain controller was to be able to join the domain on the `mgmt01-hanne` box below. I will need to make a named Domain controller once I have users and computers installed tho. (or eastman will attack me). 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5c10f1c2-6b7f-4c31-ada0-feaf3e943738)



## Configure `mgmt01` 

> **The job of `mgmt01` will be to remotely manage any server core
systems.**

* `Set network adpater to LAN` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8216368-2631-46bc-850d-57309aeeb1c1)

### Configure the Network settings 

> * Using `sconfig` from command prompt, make updates manual
> * MGMT01 should have the IP address of `10.0.5.10`
> * gateway of `10.0.5.2`
> * DNS should be set to the IP of `ad01(10.0.5.5)`
> * Hostname should be `mgmt01-hanne`
> * Join it to `hannelore.local`

> TROUBLESHOOTING: When I was trying to set the network adpater configurations, I would input the index number 1 but be met with the error in the image below. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9d0e0bfa-3c60-469a-8705-e25b2353cadc)
> 
> To mitigate this, I configured the network adapter settings through the network adapter settings in the windows GUI itself. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29933328-1b7c-4dd1-9942-a1dcbe0cc30c)

**`Joining the domain`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d5d7041f-a3cd-46fa-abee-db0314e5c531)

> To join the domain, I used the named Domain Controller on the `ad01-hannelore`. Once I install features, I will make the domain controller named so its not just administrator. 

### Install Features on `mgmt01-hanne`

> link to do that [here](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools)

* `control panel` 
* `programs` 
* `Turn windows features on or off` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2039a714-e171-4642-90c6-386254795fb8)

* `server manager` 
* `manage`
* `add roles and features` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bdad49c6-54a4-41c7-af3f-ade839767d5f)

**`go through select features process`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a31fecb-229d-48c4-b378-54655bd6d3ff)

### Using Server Manager on mgmt01, add ad01 to the list of managed servers 

> Link to do that [here](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/add-servers-to-server-manager)

* `add server` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4b2e3568-1dff-40f1-a03b-bc8550c59e19)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d412fd25-b423-47ef-910e-9aaf1b34bd2a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5737f748-bb8d-432d-8765-b277f50d1627)

> TROUBLESHOOTING: When I tried to add the server it kept saying "Kerberos authentication error". When I tried accessing the Active directory users and computers, I got an message saying that I wasn't a domain admin. I figured out that this was the reason I was getting the Kerberos error. Since I was not able to access the users and computers to see if I had any admin accounts, I went to the search bar and left clicked on Users and computers, and chose "sign in with different user" and used my `Administrator` account. Then I was able to make `hannelore` part of the administrators and it worked fine. 


## Domain Users

### Create named users 

Using `Active Directory Users and Computers`, create the following named users: 
* `han.san(normal user)
* `han.san-adm` (named domain admin)
* Add your `-adm` account to the Domain Admins group

**`local user - han.san`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a1f9258f-6e4e-41df-94f9-6e7439b0fdc5)

**domain admin - han.san-adm`**

_pw:EastManFeet26!_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1963e1b0-5ebd-40f3-8cb5-248b60f08e21)

**`add domain admin to admin group`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1c92a8ef-12c3-4732-9698-542c9de93962)

## DNS Records

> Connect to ad01-hannelore not mgmt01-hanne
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d9eaeb30-3e14-4cb6-86e7-b5d4929b9a87)

### Create reverse lookup zone for `10.0.5.0` network ID

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dfa8860d-a25f-43e1-9c74-efd66c5e25f8)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/31601631-aded-4b0f-be04-97301a1ef72f)

### Create look up zones for `fw01-hannelore` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f22765c0-f441-4e57-9965-07be9f3c0685)

### Create look up zones for `wks01-hannelore` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5510ee86-801a-4474-9e8c-8a3980264fbf)

**`Forward Lookup zones`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/73c2804e-affe-48bd-900b-d278897b1c2e)

**`Reverse Lookup zones`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0aa222e8-c8a3-4db7-9717-246952e8b4b1)

## Join `wks01-hannelore` to the domain

*`adapter settings`

**`change preferred DNS server to 10.0.5.5`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5d5363b3-d7d0-4b51-832c-0dd99b950ee8)

* `control panel` 
* `System and Security` 
* `System` 
* `change settings` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8d599240-3397-43b0-9006-09bd498e2fe9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4025bb0c-eff5-4e30-b4de-dbe11370f8b1)

> Joined with the user `han.san-adm` and password: `EastManFeet26!` 
> 
> I logged into the work station with `han.san-adm@hannelore.local and it worked! 

# Deliverable 1: Invoke powershell on mgmt01 and query the active
directory for your three Windows computers: `Get-ADComputer -Filter *` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/304e0e71-d79d-4ace-b75e-1c3f07c65476)

# Deliverable 2: Enumerate your two named Domain Users (adjust filter
for your name) `Get-ADUser -filter 'Name -like "hannelore"' -Properties MemberOf` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/26466bbd-2c47-4dc4-947a-9ed8ee8aaf2b)

# Deliverable 3: Print your DNS Server address and DNS A Records 

* `Get-DnsClientServerAddress` 
* `Get-DnsServerResourceRecord -ZoneName hannelore.local -ComputerName ad01-hannelore -RRType A 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c832669d-286a-434b-beeb-a9bcab494a6a)

# Deliverable 4: Check the first 3 hops of your route. 

_Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN
default gateway 10.0.17.2 and then out through the CYBER.LOCAL
default gateway on the 192.168.4.0/24 Network. You can use the
powershell or the traditional tracert method. Provide a screenshot._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6ecc8c89-a2ad-4450-872a-87996f9672f5)

# Deliverable 5: Deliverable 3 asked for A records. Figure out how to
enumerate all the PTR records. Provide the command and output ptr
records. Here's what the output should look like:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f22c8b48-bf43-4cd8-bb59-a5c390a8f1cb)






















































































