> ## Pre-Lab Information 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/43088299-93c9-4fc2-8cb7-0f247ac5f2e0)
> 
> ### Your vSphere Environment
> 
> * Web, nmon and docker have been deleted
> * VM's kept are ad01, mgmt01 and wks01 
> * You have new VMs, `controller(ubuntu)`, `ansible1(centos)`, and `ansible2(rocky)`
> 
> ### Networking
> * controller: `10.0.5.90`
> * ansible1: `10.0.5.91` 
> * ansible2: `10.0.5.92` 

## Linux Accounts

Create the following accounts: 

* On `Controller` created a named sudo user (hannelore) and another sudo user named **deployer**

```
sudo -i
adduser hannelore
usermod -aG sudo hannelore 
```

* On `ansible1` and `ansible2` create a named sudo user named **deployer** 

> All deployer passwords should be the same

```
#ansible1 
sudo adduser hannelore 
sudo passwd 
sudo usermod -aG wheel hannelore 

#ansible2 
sudo adduser hannelore
sudo passwd 
usermod -aG wheel hannelore
```

## Regular Setup 
* not domain joined




