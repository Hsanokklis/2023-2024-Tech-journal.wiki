### Objectives: 

* Setup `web01` 
* Install httpd 
* Configure httpd 
* Join `web01` to AD domain 

### `web01` 

* IP: `10.0.5.4`
* Hostname: `web01-hannelore`
* Named sudo user 

*** 

> ### Pre-Lab Stuff 
> 
> # MAKE SURE ITS CONNECTED TO LAN
> 
> **Make sure DHCP is active and running**
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e4325e6-064b-4228-afae-7c43c2f91583)
> 
> 


### SSH Security 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c889c9c7-dc0a-44cd-ac2e-865a18468016)


**Disable remote root ssh access within the PermitRootLogin no flag in  `/etc/ssh/sshd_config` file.**

> use the command `sudo nano /etc/ssh/sshd_config` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/790f16ff-eeab-4c2f-b52a-b71c342e7f2d)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/83b7ea0f-f2e0-4f15-b101-199b08d766ae)

_changed **PermitRootLogin** flag to no_

> Ctrl + O writes the file 
> 
> Ctrl + X to escape from nano 

**Restart sshd** 

> use commands: 
> * `systemctl restart sshd`
> * `systemctl status sshd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1fcd18ab-f533-4440-818b-b97bafaeb11f)

### change the hostname and IP in `nmtui` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06f22a90-1bc3-4c05-ba21-4c6e0b3c1d90)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3416e4ac-51d2-4e4c-be26-4411ad746c18)

### Configure the IP settings in `nmtui` 

> The IP address of a server should not change (thus we configure the IP settings manually instead of with DHCP)

> Make sure to reboot the system so the settings get applied with the command `reboot`

> Make sure that the netmask is `/24`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e1627b0-dbcf-46dc-89d2-13591f127ce3)

### Add `web01-hannelore` to DNS manager 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6d8a5e95-d8d0-47fc-add2-9f8688314710)












