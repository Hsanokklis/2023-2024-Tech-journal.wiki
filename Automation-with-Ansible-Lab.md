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
adduser deployer
usermod -aG sudo deployer
```

* On `ansible1` and `ansible2` create a named sudo user named **deployer** 

> All deployer passwords should be the same

```
#ansible1 
sudo adduser deployer
sudo passwd deployer
sudo usermod -aG wheel deployer

#ansible2 
sudo adduser deployer
sudo passwd 
usermod -aG wheel deployer
```

## Regular Setup 
* not domain joined

### Controller (ubuntu)

* Change host name of controller to `controller-hannelore
     * `vi /etc/hostname`
     * Preserve hostname in `vi /etc/cloud/cloud.cfg`
     * `reboot`

* Configure IP address via `netplan` 
   * `sudo vi /etc/netplan/00-installer-config.yaml`
   * `sudo netplan apply` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/54728d59-ec91-4b41-b01c-576b98c433e8)

* Add IP address to DNS Server


### ansible1 (centos)

* set hostname and IP address using `nmtui` 
   * `ansible2-hannelore` 
   * `10.0.5.91`
* Add IP address to DNS Server

### ansible2 (rocky) 

* set hostname and IP address using `nmtui`
  * `ansible2-hannelore`
  * `10.0.5.92`
* Add IP address to DNS Server

### Disable SSH Root Login

* `sudo vi /etc/ssh/sshd_config`

## Check connection/dns via ssh, nslookup and ping

* SSH from `mgmt-hanne` via PuTTY to `controller-hannelore`
* `nslookup controller-hannelore ad01-hannelore` 
* `ping -c1 ansible1-hannelore` 
* `ping -c1 ansible2-hannelore`
* `ping -c1 champlain.edu`

> TROUBLESHOOTING: When I was doing the `nslookup` of `ad01-hannelore` I kept getting this for the server: 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dcdab593-78e7-4c34-a363-1994749c0a47)
> 
> I thought that this was an error, as it is not the server IP address, but it turns out Ubuntu is just wonky, and it has its own DNS services, so that it caches the IP address of the server I was querying with it's own DNS. That is what the `127.0.0.53` address is. 

**SEE DELIVERABLE 1**

## Test deployer account on `controller-hannelore` 

* `sudo su - deployer`
* `sudo - i`

**SEE DELIVERABLE 2**

## Installing Ansible

* Install ansible via `root@controller-hannelore` 
   * `sudo apt install ansible sshpass python3-paramiko`

**SEE DELIVERABLE 3**

## Create `/etc/sudoers.d/sys265` on all Linux systems

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2d7f0327-f564-426c-a05b-9e49546c6e6f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b4dfd125-180b-4843-a513-d31731b6dfea)

## Create RSA Key pair on `controller`

* As the deployer user on controller, create an RSA keypair with a passphrase protected private key 
    * `ssh-keygen`
    * use defualt directory to save key
    * make passphrase

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a04415f9-1baf-4075-83e4-ad48cbcad922)

* using `ssh-copy-id`, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.
   * `ssh-copy-id deployer@ansible1-hannelore`
   * `ssh-copy-id deployer@ansible2-hannelore` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f8bad846-d84e-4193-99dc-87bfb548b2a1)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e2dbfe5-6f9b-49b9-981f-f7568ed96e69)


_Link used: https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Automation-Lab_

## Demonstrate passwordless login for ansible boxes

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e475efa-e85e-4380-a6b4-ec00950e17c7)

* `eval $(ssh-agent)`
* `ssh-add-t 14400` 

**Passwordless SSH to `ansible1` and `ansible2` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3dd31c27-df5d-43b5-aeeb-080cc4f73c0c)




















# Deliverables

## Deliverable 1: A screenshot showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ada31fe3-a0dd-4ee3-8192-7114dff7c8ee)

## Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6536cb34-248d-44ec-a81f-f2e6d7324b29)

## Deliverable 3.  Provide a screenshot indicating a successful ansible installation:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e243c25f-3142-48c3-91b1-d644821e6d55)












