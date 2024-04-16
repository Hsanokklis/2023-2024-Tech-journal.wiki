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

**Passwordless SSH to `ansible1` and `ansible2`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3dd31c27-df5d-43b5-aeeb-080cc4f73c0c)

**SEE DELIVERABLE 4**


## First run

Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the first ansible ping.  

````
pwd 
mkdir -p ansible/roles 
cd ansible/ 
echo ansible1-hannelore >> inventory.txt
echo ansible2-hannelore >> inventory.txt 
cat inventory.txt 
ansible all -m ping -i inventory.txt
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/71889300-3915-474f-bd5d-caf9421d8f55)

## Ad-hoc commands

> **Ad-hoc commands** 
> 
> These are one-off commands that are executed on the command of an ansible control node. They don't need a playbook or any additional configuration. 
> 
> Links: 
> * https://www.tutorialspoint.com/ansible/ansible_ad_hoc_commands.htm#:~:text=Ad%20hoc%20commands%20are%20commands,usr%2Fbin%2Fansible'. 
> * https://medium.com/@saurabhdahibhate50/mastering-ad-hoc-commands-in-ansible-a-comprehensive-guide-506e81dcd9b2#:~:text=Ad%20hoc%20commands%20are%20one,service%20or%20installing%20a%20package.


**Try a few ad-hoc operating system commands similar to the use of id below**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/433988ed-ad15-48f7-ad0e-4b8e89b6c464)

_This command executes the `id` command on all hosts in the `inventory.txt` file. The `id` command typically displays the user associated with the current process (UID)_


**ad-hoc ping servers in the inventory file** 

* `ansible all -m ping -i inventory.txt`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/10062c1a-7691-40fc-ad00-f3d5ecfd94c1)

**SEE DELIVERABLE 5**

Update your inventory to categorize your ansible2 host by type.  Then test ping against just the hosts under the [webmin] tag. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0997e8cc-697e-4299-80fd-a6b26df05c5e)

## Webmin playbook Installation 

The playbook installation used in the lab does not work via ansible galaxy. So I used another playbook created by Matt Compton for playbook. 

* Put the `.webmin.yml` file in the /ansible/roles directory

Link: https://git.goober.cloud/matt/sys265-ansible/src/branch/main/webmin.yml

````
---
- name: Install Webmin on CentOS
  hosts: webmin
  become: yes
  tasks:
    - name: Install required packages
      yum:
        name:
          - wget
          - perl
          - perl-Net-SSLeay
          - openssl
          - perl-Encode-Detect
          - perl-Data-Dumper
        state: present

    - name: Download Webmin RPM
      get_url:
        url: http://www.webmin.com/download/rpm/webmin-current.rpm
        dest: /tmp/webmin-current.rpm

    - name: Install Webmin
      yum:
        name: /tmp/webmin-current.rpm
        state: present
        disable_gpg_check: yes

    - name: Add fireall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled

    - name: ReStart firewall Service
      service:
        name: firewalld
        state: restarted
        enabled: yes

    - name: Start Webmin Service
      service:
        name: webmin
        state: started
        enabled: yes
````
## Execute the playbook

* `ansible-playbook -i inventory.txt roles/webmin.yml` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e0188dab-92bd-4812-aa50-2fb9bec4d6e2)

> The reason that webmin only executes on `ansible2` is because we labeled it as so in the `inventory.txt` file with [webmin].


## Login to webmin as root@ansible2

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ed27350a-6077-49a6-aaf1-36800861c91e)

**SEE DELIVERABLE 6**

## Install your own role with Ansible Galaxy

For this step I tried a variety of methods and playbooks. I first followed what @savannahc502 did and attempted to install wordpress via [this role](https://galaxy.ansible.com/ui/standalone/roles/acandid/mariadb_apache_wordpress/install/)\. After I wrote my `wordpress.yml` file, the playbook would start to run and then it would fail when it tried to start `mariadb`. I then uninstalled this role and installed [this one](https://galaxy.ansible.com/ui/standalone/roles/erickveiga02/wordpress_centos7/), that does the exact same thing. When I ran this one, I was met with the exact same mariadb error.

> Here are the steps I took for setting these up even tho they didn't work: 
> 
> * installed role 
> * Set role for ansible 1 as `[wordpress]`
> * `wordpress.yml` configuration 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9b6f0fe7-c814-4326-8e2d-3ec0f90b86cd)


I use this role to install Git on Centos: 
https://galaxy.ansible.com/ui/standalone/roles/mauromedda/ansible_role_git/documentation/

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e92f0bde-0413-4a54-953a-75911641cd7b)

**SSH into ansible1 and running git commands** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/79ebae40-868e-4382-b9f4-310d4f1a224c)

_making a clone of my repo_



![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b0e7914-107b-478b-a751-8814560f22a1)

_Pushing the file `AnsibleFun` to my Github_


**SEE DELIVERABLE 7 & 8**

# Windows Automation

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a272c07a-4259-4abe-b5c7-494d711b5d6f)

## Preparing MGMT01 for Ansible

### Start Windows Update Service 

* Open the **Services** application as an administrator
* Go to **Windows Update** 
* Change from disabled to **Automatic**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0ea76046-d099-468b-9a21-1017ff61affd)


## Install OpenSSH via Powershell Admin Prompt 

* Check for Installation with command 
   * `Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH**' 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aa2e0eb4-2f82-446a-adcd-e4e1b2ee0dc9)

> You will see above that OpenSSH client is installed but OpenSSh server is not, so we must install that! 

* Install OpenSSH server 
   * `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` 
* Once finished you will see the output below: 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/41502cd7-2fc1-4803-86e2-d03faaf8ac25)

* `Start-Service sshd` 
* `Set-Service -Name sshd -StartupType 'Automatic'` 

## Set Powershell to be the Default Shell for SSH

* `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true` 
* `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8a9dcc64-3dbd-4731-9d7d-e7915e06d852)


## SSH into `mgmt01-hanne`

> TROUBLESHOOTING: When I was attempting to ssh to `mgmt01-hanne` from `deployer@controller-hannelore` I kept being met with a **Permission Denied, try again** message. I know that my credentials were correct, and I had signed into the Admin CMD/Services/Powershell with them successfully. Initially I didn't think it was an issue with OpenSSH. The OpenSSH client was already in Windows additional features, so all I had to was install the OpenSSH server via powershell. I had no issues doing this with the lab instructions and was able to install it successfully. You will see below I attempted many troubleshooting methods to try and figure out why I was getting a permission denied errors. My last method was to uninstall both the client and server and then reinstall it. Savannah Ciak used a different method to install the server, so I used the link she followed, and it ended up working!
> 
> **start/stop sshd** 
> * `net stop sshd` 
> * `net start sshd`
> 
> **create new local account** 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/07bb5787-72a7-4529-b53b-c450d695a129)
> 
> _Link used: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser?view=powershell-5.1_
>
> **view/change sshd file** 
> * `notepad %programdata%\ssh\sshd_config`
> 
> **Uninstall client/server** 
> * in Settings --> Manage Optional Features, I uninstalled the client and server 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f94e9bd8-31e1-4a86-b82b-87e55ec50a11)
> 
> **Reinstall with different method** 
> * Download `OpenSSH-Win64` zip (https://github.com/PowerShell/Win32-OpenSSH/releases)
> * `Unblock-File .\Downloads\OpenSSH-Win64.zip`
> * `Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .`
> * `Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'`
> * `&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX`
> * `C:\OpenSSH-Win64\install-sshd.ps1`
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/031dc9bb-28f8-4a31-9638-61b3b5a8be16)
> 
> * `&sc.exe config sshd start= auto` 
> * `&sc.exe config ssh-agent start=auto` 
> * `&sc.exe start sshd`
> 
> **Make sure Windows Defender Firewall is open for port 22**  
> * New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 Program "C:\OpenSSH\sshd.exe"`
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5682705a-9135-484f-9bb5-e91a95238e32)
> 
> * make sure to make set powershell as the default to shh as seen above


**SEE DELIVERABLE 9**

> reboot for windows `shutdown /t 0 /r`

## Update Inventory File with new group 

Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8df32e2a-e9d3-4b25-8e0c-1b1f05051f5f)

**SEE DELIVERABLE 10**

## Add `wks01-hannelore` to inventory 

Add wks1 to your inventory under the windows category and rerun the win_ping. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/62a13792-2a7c-4a9e-9036-53692fc80597)

## Add SSH Service on Windows with steps above

SSH services were no installed on Wks as seen in the screenshot below, so we have to install them, like we did above. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9ef2ac01-eaef-4812-a901-dbf91fa95b6f) 

* Download `OpenSSH-Win64` zip (https://github.com/PowerShell/Win32-OpenSSH/releases)

````
Unblock-File .\Downloads\OpenSSH-Win64.zip
Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .
Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'
&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX C:\OpenSSH-Win64\install-sshd.ps1
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/031dc9bb-28f8-4a31-9638-61b3b5a8be16)

````
&sc.exe config sshd start= auto
&sc.exe config ssh-agent start=auto
&sc.exe start sshd
````

**Make sure Windows Defender Firewall is open for port 22**
  
````
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 Program "C:\OpenSSH\sshd.exe"
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5682705a-9135-484f-9bb5-e91a95238e32)

**Set powershell to be default shell for SSH** 

````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````



## Fix the `wks01-hannelore` ping problem 

* Add the lines below to a `ansible.cfg` file 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/334bcc21-a4c8-4061-be44-33903691e301)

> I fixed the problem by waiting a week and then uninstalling and reinstalling things again and it worked!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9d120378-26ba-4a32-b6f3-1cfb36b9e862)


## Software deployment using win_chocolatey

Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

### Creating the `windows_software.yml` file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/89915d23-9cd2-4798-bdc9-0549820bde2d)

### Installing Chocolatey manually 

> Install on both `mgmt01-hanne` and `wks01-hannelore`

* `Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`

> Link used: https://chocolatey.org/install

### Run playbook 

* `ansible-playbook -i inventory.txt roles/windows_software.yml -u han.san-adm@hannelore.local --ask-pass` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2341934b-7901-4ef3-b1cb-69560d04e806)

## Add Notepad++ to `wks1` and `mgmt01`

See if you can figure out how to add the Notepad++ for windows package to wks1 and mgmt01.  Rerun your playbook.  

* to do this, I added a line in the yml file that said `notepadplusplus`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1f0e3e17-bc0c-4173-a366-7982ff6b1735)

## Re-run playbook

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8c3043a2-0578-4783-be81-c8cc3278ac84)


# Deliverables

## Deliverable 1: A screenshot showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ada31fe3-a0dd-4ee3-8192-7114dff7c8ee)

## Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6536cb34-248d-44ec-a81f-f2e6d7324b29)

## Deliverable 3.  Provide a screenshot indicating a successful ansible installation:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e243c25f-3142-48c3-91b1-d644821e6d55)


## Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot that shows passwordless authentication and then passwordless elevation to root on each system.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9bbccb49-0eae-4072-ad42-8e5fc1b429c1)

## Deliverable 5.  Provide a screenshot of one of your executed commands (not id)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e3bebae-208e-4e1b-81b3-6959eb37f767)

## Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9316e3a-c223-4850-8102-4bd22116747f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/42a29f9d-6ccf-4110-a916-f64016a2401e)

## Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e92f0bde-0413-4a54-953a-75911641cd7b)

## Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f2b9e751-5344-4bbc-9e4a-5ef4b3ddd826)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5e1c086-c848-494c-9182-a792a199e87c)

## Deliverable 9.  Provide a screenshot that shows a successful ssh login to a powershell prompt from controller

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0469a4dd-d575-46fb-870b-7f34ab2be6b2)

## Deliverable 10.  Provide a screenshot that shows a successful win_ping from controller to mgmt01.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/03b9b456-79db-43c6-adc5-325c4864ed24)

## Deliverable 11.  Rerun the playbook with successful pings on wks1 and mgmt1 similar to the one below

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d89b74a9-fe64-4e92-8ca5-0b36566321d9)

## Deliverable 12.  Provide a screenshot showing the successful playbook run and software Installation

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/805009a4-706b-4c0f-b7e5-a710508119b5)

## Deliverable 13.  Provide a screenshot from an ssh session to mgmt01 that displays installed packages similar to the one below, notepad++ should be there.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a7c93e57-df1f-4d44-b855-65d06029926f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee8190a1-58d5-4247-9fc1-4d9f8335b349)

## Deliverable 14.  Link to your wiki.  You should clearly document the commands used to install ansible on your controller, prepare linux and windows hosts for automation, as well as upload and link your various ansible specific configuration files and playbooks used in the course of this lab.




























