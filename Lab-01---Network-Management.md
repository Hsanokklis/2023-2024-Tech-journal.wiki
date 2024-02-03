> ### Helpful Information 
> 
> [Infrastructure Notes](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/SYS-265%3A-Infrastructure-Notes)
> 
> In this lab we are going to configure `SNMP` services on `fw01`, `web01`, and `ad01`. We are going to configure a network monitoring system called `nmon01`, where we will query our systems for `SNMP` properties. 
>
> `SNMP` ---> 
> **Simple Network Management Protocol** is a protocol for managing and monitoring networked devices. Net admins can monitor devices such as, routers, switches, servers, printers, etc. SNMP is essential for network management and monitoring. The most widely used version of SNMP is version 3 since its the most secure. Version 1 and 2 are not very secure, but some systems still use them so we cannot get rid of them. 
> 
> SNMP operates by using a client-server model, where the managed devices (servers, routers, etc.) are the servers, and the management systems (network management software) are the clients. The protocol allows the management systems to retrieve information from the managed devices, as well as to send configuration changes and control commands to them. 
> 
> **Key SNMP Components: --->** 
> 
> * **Managed devices**
>    * These are devices on the network that are monitored and controlled using SNMP. They have `SNMP agents` installed to collect and store information about the device.  
> * **SNMP Agents**
>     * Software modules within managed devices that collect and store information about the devices statis and activities. 
>     * They respond to SNMP queries from management systems and can also send alerts or notifications when predefined thresholds are reached. 
> * **Management systems/SNMP manager:** 
>     * These are systems or software applications responsible for monitoring and managing the network. They communicate with SNMP agents on managed devices to retrieve information or send commands. 
> 
> **Management Information Base (MIB) --->** 
> 
> SNMP uses a hierarchical structure called a Management Information Base (MIB) to organize and represent the information collected from managed devices. The MIB is a database that defines the structure and organization of the data accessible through SNMP. 
 
## Lab Pre-requisites 

### Configure `web01-hannelore` 

> * Connect to the LAN 
> * disable remote root ssh access within the PermitRootLogin no flag in `/etc/ssh/sshd_config` file with command `sudo nano /etc/ssh/sshd_config`
> * restart `sshd` 
> * `useradd hannelore` 
> * `passwd hannelore` 
> * `usermod -aG wheel hannelore`
> * change hostname and IP in `nmtui`
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b18f27ea-27ff-455a-bcda-70a252037a89)
> 
> * add `web01-hannelore` to the DNS manager
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a6b2253a-8465-4c74-9759-eb94458d37d0)
> 
> TROUBLESHOOTING: This is fairly random, but I wanted to ping ad01 from workstation because I could not remember if that was the box that required me to turn off the firewall or not. So I went to turn it off and It prompted me for admin credentials, everything I put in did not work. so I did the command below to view the admin accounts: 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4ba800a2-f485-4c29-afe8-e50f533bd373)
> 
> I did it with `Administrator` with the pw of `4Hannelore` and it worked, but I was not able to do it with any of my other admin accounts. 

## Configure fw01's SNMP Service

### Enable SNMP Services on pfsense 

* Go to **services** 
* **SNMP** 
* **Enable the SNMP Daemon and its controls** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/203e6abf-bad9-45e9-996d-ca2fa50cd088)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4f751df9-a78f-4a16-a945-c9ddcbc5f1fe)

> MAKE SURE TO SAVE AT THE BOTTOM 

### Restart the SNMP service

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/47a5fc93-f70a-41d6-a160-bc2f015361fe)


> I created a user in `fw01-hannelore` so that I could ssh into the system. Turns out I do not need to do this, ssh is just disabled so if I wanted to I could go turn it on and use the vm like a normal freeBSD box, but I don't need to for these lab purposes. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9d54824-78ec-4548-b68a-fcb7fafd3913)

## Configure `nmon01-hannelore` 

> * Connect to the LAN 
> * disable remote root ssh access within the PermitRootLogin no flag in `/etc/ssh/sshd_config` file with command `sudo nano /etc/ssh/sshd_config`
> * restart `sshd` 
> * `useradd hannelore` 
> * `passwd hannelore` 
> * `usermod -aG wheel hannelore`
> * change hostname and IP in `nmtui`
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd5c59f8-631e-4d77-8bc4-73351f52b6b7)
> 
> * add `nmon01-hannelore` to the DNS manager
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b0de2349-6c78-40d9-acbb-0260ca3f8b05)
> 

### Install and test SNMP Client on nmon01

* `SSH` into `hannelore@nmon01-hannelore`
* `sudo yum install net-snmp-utils` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8df2cfa8-4105-4c39-b64e-49bb04df44a2)

# Deliverable 1. Take a screenshot of the output that shows some of the SNMP values from fw01

* `nslookup fw01-hannelore` 
* `snmpwalk -Os -c SYS265 -v2c fw01-hannelore system` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/52fe2722-3145-4c19-87a3-597329c92867)

## Install SNMPD (a SNMP Server) on `web01-hannelore`

* `ssh` to `web01-hannelore` 

> TROUBLESHOOTING: I kept not being able to SSH into web01 and nmon01 without going back into the box and checking the nmtui. To fix this I had to set the IP settings to `manual` instead of automatic since the automatic IP address just kept overiding the ones I put in. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dbd9544a-4651-4ce5-9a32-d128aa286b23)

## Install SNMPD (a SNMP Server) on web01

> By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or
Powershell/SSH and a named sudo account.

* Install with `sudo yum install net-snmp-utils net-snmp`

**The default snmp configuration does not suit our purpose. Make a backup copy of
/etc/snmp/snmpd.conf and create a new/blank version**

* `cp snmpd.conf snmpdBackUp.conf` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d7f95929-4e15-4648-810e-35579baef8ee)

### Edit your new `snmpd.conf` to reflect the following 4 lines:  

* `com2sec my Network 10.0.5.0/24 SYS265
* `group myROGroup v2c myNetwork 
* view all included .1 80
* access myROGroup "" any noauth exact all none none

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0d2e77e8-171f-4b61-b8b3-af6f101f4b66)

> VIM helpful commands
> * `gg` brings you to the top of the document 
> * Press lowercase d and then hold down shift to get uppercase G, to delete all the lines in the file. 

### enable and start the snmpd service

* `systemctl enable snmpd`
* `systemctl start snmpd`

### check the status of the snmpd service and debug any errors

* `systemctl status snmpd`

### allow port 161/udp or the snmp service through the firewall permanently

* `firewall-cmd --permanent --add-port=161/udp`
* `firewall-cmd --reload`
* `firewall-cmd --query-port=161/udp`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e25c116-33ea-4f9e-9028-67c953d4e0fd)

# Deliverable 2. Provide the output from the following command run on `nmon01`

* ssh to `nmon01-hannelore`  
* query web01-hannelore with `snmpwalk -Os -c SYS265 -v2c web01-hannelore system`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8d263850-fc0f-46f8-bad4-6c4c5f4d98df)

## Install SNMP Service on AD01

> Figure out how to install the SNMP Service Feature on AD01 using **Server Manager on MGMT**

* Go to server manager 
* All Servers (make sure the ad server  is there) 
* left click --> Add roles and features

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d5f4e6b3-ac6f-4f5b-9934-ee22e941bf5b)

* add `SNMP service` feature 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd4c3059-8d6c-4b61-bb2c-b137efd2f8fc)

## Install SNMP Tools on MGMT01

> Figure out how to install the **SNMP-Tools Remote Administration Feature** on `MGMT01-hanne`

* Go to server manager 
* Go to add roles and features (for mgmt01-hanne) 
* Go to features 
* Go to `Remote Server Administration Tools`
    * `Feature Administration Tools`
    * `SNMP Tools`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/516e3e64-3805-4a46-8c97-f7f011e71d55)

## Enable Remote Management on AD01

> Remote Computer Management does not work immediately for our remote AD01 Server due to
firewall restrictions as seen in the error message.

### We will fix this by invoking a remote PowerShell session with AD01 from mgmt01. Figure out how to do that.

* click on ad01 and go to Windows PowerShell 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/30e9c453-9d93-4347-beb8-1e7ab97ec038)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5fba7214-35b9-4fd0-a410-1ed686aaf4fe)

### Change the firewall rules by enabling the "Remote Event Log Management" Firewall group

> When we do computer management from ad01-hannelore we get an error and in order to get rid of that error we must enable the settings on ad01 via powershell. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/babeeb8f-4edb-4a1d-921d-8424ce39edce)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/54db4bc1-a605-4a5a-a78b-4623b0fca746)

* `Set-NetFirewallRule -DisplayGroup "Remote Event Log Managemet" -Enable True` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3a41250f-0c8b-4e8a-bbfd-af08a0e20341)

> The error when clicking on Computer Management should have gone away now. 

## SNMP Service Security Properties on AD01

### Adjust the SNMP service properties on AD01 to add the SYS265 community string and
limit queries to those from nmon01

* go to services and applications 
  * services 
  * SNMP service

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1f720ba2-5fbf-4452-9cbb-2df495e95afb)

* SNMP Service Properties 
* Add Accepted Community name

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b0494024-fe32-49aa-be86-c69ba77e1369)

* Accept SNMP Packets from `nmon01-hannelore`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9d3314f8-0495-4b17-9995-2fd98271220f)

* Restart the SNMP Service on ad01

## Query AD01 from nmon01

> From nmon01, find out how much snmp information is available. In this case, 11843 lines were returned from the SNMP query to ad01.

* `snmpwalk -Os -c SYS265 -v2c ad01-hannelore | wc -l` 
   * You'll see that 12023 lines were retuned 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37bae7de-1326-41c7-8ff6-521a3fc566e3)

# Deliverable 3. Provide the output of the SNMP system values on ad01 with the following command: 

* `snmpwalk -Os -c SYS265 -v2c ad01-hannelore system`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5b5e9b2-57c4-49a9-ac97-f204dab1b971)

## Capturing SNMP packets `nmon01-hannelore` ---> `web01-hannelore` 

On `web01-hannelore`, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format.

# Deliverable 4. Provide a screenshot from the tcpdump session on web01 that shows the clear text community string. Remember, anyone in a position to grab packets between nmon01 and the target can see this string.

* `sudo tcpdump -i ens192 port 161 -c10 -AAA`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e52e041-2742-494b-b559-89ebc00095da)

# Deliverable 5: Additional Research 

### TCP DUMP 

A packet analyzer that allows you to capture and display network traffic on a system. It's an helpful tool for networking troubleshooting, monitoring and analysis, and it can capture both incoming and outgoing packets. 

**Output** 
* displays information about captured packets including: 
   * source/destination IP addresses 
   * protocol 
   * packet size 
   * timestamp 

**Common Options** 
* `-i` 
  * used for specifying the network interface
* `-n` 
   * used for displaying numerical addresses instead of resolving hostnames 
* `-c` 
   * used for limiting the number of packets to capture

_Sources:_
* _https://opensource.com/article/18/10/introduction-tcpdump_ 
* _https://www.techtarget.com/searchnetworking/tutorial/How-to-capture-and-analyze-traffic-with-tcpdum_
* _https://www.ibm.com/docs/en/aix/7.1?topic=t-tcpdump-command_ 

***

### Community String 

Community strings are used in SNMP to authenticate and control access to information on a network device, such as a router or switch. 

The community string acts as a basic form of authentication between the SNMP manager (the device making SNMP requests), and the SNMP agent (the device being monitored). It functions like a password, allowing the SNMP manager to access information on the SNMP agent. 
 
**Read-Only Community Strings (RO)**
* String the provides read-only access to the SNMP agent. 
* Allows SNMP manager to retrieve information and monitor the device's status, but does not permit making changes to the device's configuration. 

**Read-Write Configuration (RW)** 
* String that provides read and write access to the SNMP agent 
* In addition to retrieving information, the SNMP manager with the read-write community strong can also modify the device's configuration settings. 

_Source:_ 
* _https://www.paessler.com/whatisansnmpcommunitystring#:~:text=The%20%E2%80%9CSNMP%20community%20string%E2%80%9D%20is,along%20with%20an%20encryption%20key._ 

***

### SNMP Versions 1, 2 and 3

**`Version 1`** 
* Released 1988 
* Operates over UDP and uses community strings for authentication 
* Main drawback - lack of security features 
   * Communication between devices is in clear text 
   * no support for encryption or strong authentication 

**`Version 2`** 
* Release year: 1993 
* Includes additional protocol operations and enhancements in the structure of management information 
* Has 2 versions 
   * SNMPv2c (community-based) ---> More widely adopted 
   * SNMPv2u (university)  
   * still lacked proper security features

**`Version 3`** 
* Release year: 1998
* Most recent/widely adopted version of SNMP 
* Includes --->  message integrity, authentication, and encryption of SNMP packets
* Has security models, security levels, and the use of usernames/passwords instead of community strings 
* Most secure version.  

While SNMPv1 and SNMPv2 are still in use, SNMPv3 is recommended for environments where security is a significant concern. SNMPv3 provides better authentication and encryption mechanisms, making it more suitable for modern network management practices.

_Source:_ 

* _https://www.dpstele.com/snmp/v1-v2c-v3-difference.php#:~:text=V1%2C%20v2c%2C%20and%20v3%20are,monitoring%20equipment%20that%20supports%20SNMP._





























