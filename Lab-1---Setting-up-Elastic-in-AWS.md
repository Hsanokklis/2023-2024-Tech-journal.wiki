### Lab Outline 

Part 1: 

* Configure an Ubuntu Server in AWS that you can SSH into

Part 2: 

* Install Elasticsearch on that server
* Install Logstash on that server
* Configure a test pipeline from Logstash to Elasticsearch
* Install Kibana
* Successfully query log data using Kibana

> CLICK start lab when going into the box 
> 
> The boxes time out every 4 hours, so once you reboot you will have a new IP address (so keep that in mind)
> 
> When you create your key pair, it stores the public key on amazon and downloads the private key to your downloads
> 
> When we interact with the address from Champlain we have to ssh with the public 1pv4 address 
> 
> ssh -i .\hannelore-elk.pem ubuntu@'ipaddress'
> 
> Security groups are essentially firewalls that are attached to your instance

*** 

# Part 1: Setting up Ubuntu in AWS 

### Step 1: Accessing the Learner Lab


### Step 2: Launching a Ubuntu Server

**Use the Services search bar and search for “EC2”**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/31753a82-1556-4965-a930-b5bc8863edeb)

**Click EC2 to get to the EC2 Dashboard** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b91da35b-3cc2-4ed5-ae87-dd4460c8bf91)







