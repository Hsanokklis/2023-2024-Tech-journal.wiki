![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2f7a987e-7fe2-4c99-a56d-c4cfd7fe3dbc)


**On `ad02-hannelore` install DHCP services on `fs01-hannelore`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/01f52a3e-29b0-4c4e-a609-f6c5ab605f9d)
 
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce0906a5-f60e-4810-a557-1fe08a84599a)

**DHCP Post Configuration Wizard**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f61c5806-86cc-4951-a597-7aa8c74aab4b)

_Setting the user to authorize DHCP is the AD DS_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e6e67cc6-6355-4b87-a480-3f0883c0d087)

**On `fs01-hannelore` install the dhcp package`**

I used this link to install and configure dhcp: 

* https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell

> Troubleshooting: The command I found to install powershell wasn't recognized as command. 
> 
> This is because its a powershell command, and commands in powershell are different them commands in regular windows, so it wasn't working. 
> 
> to get into power shell you just need to type `powershell` in the terminal
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd9335f7-7020-44a4-ae81-b495095552e4)
> * You know you are in Powershell if you see `PS` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/116aa95d-a3f0-4501-af93-52a8e2e0108d)

> Command to install DHCP services `fs01-hannelore` ---> `Install-WindowFeature DHCP -IncludeManagementTools`

**verify that the DHCP server is authorized in Active Directory**

`Get-DhcpServerInDC`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bda1e1b7-9e01-4abf-bbb8-b017dae156fd)

### Make a new IPv4 Scope 

`Add-DhcpServerv4Scope -Name "FeetTime" -StartRange 10.10.5.100 -EndRange 10.10.5.150 -SubnetMask 255.255.255.0`

>TROUBELESHOOTING: I kept getting an error message when I was adding the scope, but the last one I got was saying that the resource was already installed, which means the scope should have already been set, but I was confused how that could have been true if everytime I exectuted the command I got an error message. 
> 
> To see if the scope was actually applied I found a command to check the IPv4 scopes on the machine
> 
> 
> `Get-DhcpServerv4Scope -ComputerName "fs01-hannelore"`
> 
> link: https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4scope?view=windowsserver2022-ps
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2e762e52-b63a-4b0e-9d1d-77f450195031)

### add the DHCP feature to get the DHCP GUI 

> Make sure its installed on the correct box. I installed it on `fs01-hannelore` the first time and that didn't do anything because `fs` is a command-line interface so I can't access a GUI. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b5a1417-afcb-457d-97d9-20bac04c6ae6)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06d43249-e572-4ca9-9922-e9c1c63dfc19)

_now the DHCP tool is there!_

### Configure DHCP on `fs01-hannelore` 

**add `fs01-hannelore` as the new server** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce92b27b-4ea0-4bce-9eab-acd978f22368)

**Go to `New Scope` and get `Scope Wizard`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ca550a68-f8f7-420a-a0b1-40af76729430)

**Give the scope a name** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5ad5a9b4-11b7-47ab-b285-29d34dc9432a)

**Configure scope range and subnet mask**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/50d43a9d-6b61-486e-8586-fcf59586ba0d)

**Add the default gateway** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1c7ceaf5-9276-40f3-a1f4-2b13dcb97c5d)

** DHCP scope is successfully added** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4d1a1436-c466-4123-890d-9bf74353ee9d)


### Deliverable 1.  Provide a screenshot of ipconfig /all from wks-assessment.  It should show that DHCP is now being provided by FS01 and all network parameters are consistent with those provided by the former dhcp01.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eaa17174-909e-40e3-be21-b9c65d6c8455)

### Deliverable 2.  Provide a screenshot of DHCP leases that include wks-assessment.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/22ddf70c-49fd-437c-865b-addb9fce063a)

### Deliverable 3.  Provide a URL for your tech log entry on how to configure the Windows DHCP Server and any management components that were required for this lab.



























