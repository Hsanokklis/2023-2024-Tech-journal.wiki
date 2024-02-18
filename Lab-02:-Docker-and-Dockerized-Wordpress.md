> ### Pre Lab Info and Specifications: 
> 
> In this lab, we are using **ubuntu** rather than CentOS 
> 
> Will need to figure out how to use: 
> * netplan to configure a static IP address using `/etc/netplan/00-installer-config.yaml` 
> * update `cloud.cfg` to save the new hostname 
> * manually update the hostname
> * the hosts file 
> 
> **Configurations to be done:** 
> * Network System (LAN) 
> * DNS records 
> * hostname 
> * domain suffix (joining the domain) 
> * named sudo user 
> * disable remote root SSH
> 
> _Note: Ubuntu has different groups for admins than CentOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in)_
> 

***

## `Docker01-hannelore` configuration

### Connect `Docker01` to LAN 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/087a5e53-e7f0-4092-b988-c23a0aa45c3d)

### Make a Named sudo user

* `adduser hannelore` 
* `usermod -aG sudo hannelore`
* `groups hannelore`
    * to view the group the new user is in 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7cccb4ce-b0f1-4c13-98dd-e3b4361d8f50)

_Link used: https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-20-04_

### Configure Network settings with Netplan

* `sudo vi /etc/netplan/00-installer-config.yaml`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6c45e9b1-2c12-478b-80d8-3e18335ec91d)

* `sudo netplan apply`

> NOTE: NETPLAN IS A LITTLE MENACE ABOUT INDENTATION, so you have to be exactly right with the indentation or the configuration will not work. 

_Links used:_ 
* _https://gal.vin/posts/2023/ubuntu-static-ip/_ 
* _https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux_ 
* _https://stackoverflow.com/questions/67749581/ubuntu-2004-netplan-errorerror-in-network-definition-unknown-key-nameservers_

### Change the Hostname to `docker01-hannelore` 

* `hostnamectl set-hostname docker01-hannelore`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7ea7f6db-6693-496c-a3c4-9774fd65278d)

> You can also change the "pretty" hostname which is the hostname that is displayed to the user and not the one that other devices know the machine by. The command for that is `hostnamectl set-hostname "new-hostname" --pretty`

* `sudo vi /etc/hosts`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f2b9644f-7773-48d2-82bc-b1d79a4dba30)

_Link used: https://phoenixnap.com/kb/ubuntu-20-04-change-hostname_ 

_Link: https://pimylifeup.com/ubuntu-hosts-file/_

> add the IP and hostname to the bottom


### update `cloud.cfg` to save the new hostname

* `vi /etc/cloud/cloud.cfg`
* add `hostname: docker01-hannelore` under `preserve_hostname: truehannelore` 
   * this makes it so that `cloud.init` doesn't override the hostname on reboot

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c2371eff-acca-42e2-af4e-3563285ee8d0)

> alternatively you can use the command `sudo hostnamectl set-hostname my.persistent.hostname` to make the hostname persistant 

> In Ubuntu (and other Linux distributions), cloud-init is a package that handles early initialization of cloud instances. It's commonly used in cloud computing environments like Amazon Web Services (AWS), Google Cloud Platform (GCP), Microsoft Azure, and others.
> 
> cloud-init facilitates the automatic configuration of instances when they boot up for the first time or when they're launched. It supports various cloud providers and allows you to specify configuration details like setting up users, SSH keys, hostname, networking, packages to install, and much more through configuration files.
> 
> https://cloudinit.readthedocs.io/en/latest/ 

_Link used: https://stackoverflow.com/questions/38113380/how-do-i-stop-cloud-init-from-overwriting-my-hostname-on-aws-centos_ 

### disable remote root SSH

* `sudo vi /etc/ssh/sshd_config`
* Set `PermitRootLogin` to `no`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6371c93f-07fc-40ec-a6ce-31dcc9d45452)

_Link used: https://www.ionos.com/help/server-cloud-infrastructure/getting-started/important-security-information-for-your-server/deactivating-the-ssh-root-login/_


### Create DNS records for `docker01-hannelore` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/90f46703-c969-4ee5-a236-cdf3ff1b7a72)

### Join `docker01-hannelore` to the domain 

* `sudo apt-get realmd`
* `realm discover hannelore.local` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/728c8059-2b8c-4cd7-9aae-6e96cdfd45e4)

* `sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit` 
* `sudo realm join hannelore.local`
* `realm list` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4f255b3c-27f6-401b-b4ea-07c8ba1e11e2)


> TROUBLESHOOTING: I went down a rabbit hole when trying to join `docker01-hannelore` to the domain and I messed somethings up in my configurations. I followed [this video](https://youtu.be/3TPgxpjgYsU?feature=shared) to attempt and do this but ended up causing more issues then not. 
> 
> I did these commands: 
> * `systemctl disable systemd-resolved.service`
> * Editied the `/etc/resolve.conf` file 
> * changed the name server to `10.0.5.5` 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b3d61fb2-e082-4ab6-838c-a54c9addea1d)
> 
> After doing this and editing the `resolv.conf` file, it disappeard and then my machine could not resolve the hostname of `docker01-hannelore`. To fix this I had to start the systemd-resolved service again with: 
> * `systemctl enable systemd-resolved.service` 
> * `systemctl start systemd-resolved.service`  
> 
> This fixed the issue and below is the file back and good after I joined the domain in the correct way. _(Maybe when a file says do no edit, you shouldn't edit it.)_
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/747384cb-7df6-4589-9e82-267d72400c09)
> 

## Deliverable 1.  Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 

**Successful SSH to `docker01-hannelore`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5fdeb1ce-2094-4802-8341-27d2c7e668e5)


**sudo, hostname and ping**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f4d3012-b817-4a71-9ca6-d562c560868b)

## Install Docker

* `sudo apt update` 
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
* `apt-cache policy docker-ce`
* `sudo apt install docker-ce` 
* `sudo systemctl status docker` 

_Link used: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04_

## Deliverable 2.  Confirm the Docker Service is running 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b7258ca7-055e-4bf3-a1bd-b0bea53f3e36)

## Deliverable 3.  Confirm that your sudo user can access and print out version information 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bd73f291-a964-4b7e-87cf-82b7d70b0d61)

## `Docker Hello-World`

## Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e8ea363-213a-4828-9a70-8bdbd1c8e93e)

## Install Docker-Compose

* `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `docker-compose --version`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c3c20915-6f50-4791-ae65-d575a94e350c)

## Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/54047b63-c155-4fde-8c75-1fb795cff2cd)

## Hello SYS265

The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

* `docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"`

## Deliverable 6.  Provide a screenshot similar to the one below showing your "Hello Message"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a41b5912-e6ad-45c3-8ceb-584f7d650821)

**Listing docker images**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9e05ba95-abce-42f3-81fe-897b94d8a3f3)

## Docker Arch Linux Container

**do the following commands:**
* `cat /etc/lsb-release` 
    * Print out the current version of Ubuntu on docker01
* `echo "Current Kernal is: $(uname -a)"` 
     * Print out the current version of docker01's linux kernel
* `docker run -it archlinux /bin/uname -a`
     * Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
     * Print out the kernel being used by the Ubuntu container.
   

## Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7df4072e-4da0-47d9-9ba1-1a90140e863b)

## Docker Web Application

The following command will pull down the image, application and dependencies associated with a simple python web application.
* `docker run -d -P training/webapp python app.py` 
* `docker ps`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1aa736d6-3779-44af-af07-d13b3c91d6a5)

## Deliverable 8.  Research the docker run command.  What does the -d and -P mean?

The `docker run` command runs a command in a new container which will pull and start the container. 

`-d` or `--detach` means that it will run the container in the background so that it doesn't occupy the current terminal session. 

`P` or `--publish-all` will publish all exposed ports to random ports meaning that docker binds each exposed port within the container to a random port on the host machine. 

_link used: https://docs.docker.com/engine/reference/commandline/container_run/_

## Docker Networking

Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d7aa90c3-3944-40ed-b9f3-e7c8d073cca9)

_We will call this “PortX”_


### Add port 32768/tcp to firewall

Docker has configured **packet forwarding** on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (49153/tcp in this case) that shows up in docker ps through your firewalld firewall and reload.

* `firewall-cmd --permanent --add-port=32768/tcp` 
* `firewall-cmd --reload` 
* `firewall-cmd --query-port=32768/tcp`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1c05b8c0-8af4-4e28-aaee-3c0b1c8308cf)

## Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a666230c-ab25-4b1c-92c6-29d996e72a91)

**stop the testapp** 
* `docker ps` 
* `docker stop stoic_sutherland` 
* `docker ps` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ba430660-b001-4f5b-8c07-b4ade1d29036)


> TROUBLESHOOTING: For this deliverable I had to use a web browser to browse to docker01. I refused to do it on internet explorer, so I attempted to download Google chrome via internet explorer.  There were a few problems with doing this, but I highlighted my steps below --> 
> 
> * I found the Internet Explorer.exe in the C:\Program Files (86x) 
> * I attempted to get to the chrome download page, but it would not load so I went to `tools` and `trusted sites` and added google.com as a trusted site. 
> * I attempted to set the security levels down, but I did not have access, so I ran Internet Explorer as Admin, and I was able to change the settings, but this still didn't work. 
> * I ran the `msconfig` via the `run` application and enabled downloads and I also went into User Access Controls and turned it down to the lowest number. Doing this worked!
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7f88e15b-8961-483a-b281-cf3449e79fad)
>
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b1a72dd8-e241-485e-9b0e-03d77829c117)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3cfd1473-8465-4487-bf77-72eb41d3b833)
> 
> YOU SHOULD SET YOUR SECURITY POLICIES BACK TO THE DEFAULT ONCE YOU HAVE DOWNLOADED WHAT YOU NEED TO!
> 
> While going through all the trouble to get Google chrome I also decided to download Putty as I have been actively attempting to avoid it, but alas I should learn to use it eventually.
> 
> https://www.ssh.com/academy/ssh/putty/windows


## Dockerized Wordpress

In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

> **Docker Compose vs Docker** 
> 
> A Dockerfile is a text document with a series of commands used to build a docker images. Docker compose is a tool for defining and running multi-container applications.
> 
> Docker run is entirely command line based, while docker-compose reads configuration data from a YAML file, and docker run can only start one container at a time, while docker compose will configure and run multiple.  
> 
> _https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Docker-run-vs-docker-compose-Whats-the-difference#:~:text=The%20key%20difference%20between%20docker,will%20configure%20and%20run%20multiple._

### Configure a wordpress image 

Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb69983b-882b-4b63-80de-bb701e5482e4)

I did this using this guide --> https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml

**Make a project directory** 
* `mkdir WordPressProject`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b3b30458-2e52-4849-9d17-cc70f24dac64)

**Make a docker-compose file` 
* `docker-compose.yml`
* paste into Nano --> 
   * shift right click 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d325919d-d3e8-417c-9d26-8ac56427c746)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/17c22226-78df-426f-83b3-dc760d7446f6)

```` 
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
````

* `docker-compose up -d`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f166965-1c79-474a-8d57-b63669504e8f)

* `docker ps`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8fd10911-2bac-4ef3-accf-fc20b39769eb)

### Successful Connection to WordPress Via a browser!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8d5f6d4c-99b8-4801-8f9b-d16adbbd1834)

## Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/260a8805-11b9-46e0-bda4-aa3bfbc2085b)

























 










































