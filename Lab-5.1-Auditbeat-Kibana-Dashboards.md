## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 3.82.245.175`
> 
> to access your instance `ssh -i hannelore-elk-key.pem ubuntu@public key`
> 
> Private IPv4 address is : `172.31.87.23`
> 
> When next login your system make sure to start everything again
> * Start in this order: Elasticsearch, Logstash, Kibana
>
> To get to the kibana dashboard type `http://public-ip:5601` into your browser

## Helpful Vocab!

## Lab Prep 

1. Access AWS Console and make sure Instance is running
2. SSH into instance - and
   * Start elasticsearch
   * Start Logstash
   * Start Kibana
   * Start Auditbeat
3. Make sure that you can access Kibana and see some data from Auditbeat

## Step 1: Security Monitoring with Auditbeat

_For this lab, you will utilize the Auditbeat Dashboards to find evidence of activities that you perform on the server._ 

### Data Generation

**Install a new package** 
* Install 7zip (apt install 7zip)

**User Creation** 
* Create a new user on your ubuntu server with the adduser command

**Allow password authentication** 
* Edit /etc/ssh/sshd_config and change “PasswordAuthentication” from No to Yes
* Restart sshd (systemctl restart sshd)

**Use SSH to login as your new user** 
* Can open a second terminal/Powershell
* Ssh your_new_user@your_public_ip

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a7e85d6a-6c86-4929-b51c-7038069b857d)

**As the new user** 
* Try “curl”-ing for a web page
* Use google’s nameserver for DNS lookups
   * Type “nslookup”
   * At prompt, type: server 8.8.8.8
   * Then, query for some domains like champlain.edu
   * Type “exit” to leave nslookup prompt

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2aba4b8c-5f53-41ee-a06f-79552efe92d7)

### Data Identification


















