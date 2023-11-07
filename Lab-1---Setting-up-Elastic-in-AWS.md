# ADAM UPDATED THE LAB IN THE ORIGINAL GOOGLE DOC GO AND GET THAT 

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

**Click on the Instances-Instances Menu on the left pane**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a89922f7-a2fd-4868-8d23-41b4459e9210)

**Click the Orange “Launch Instances” on the Right**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/046c2583-8b86-43fa-b6fc-47e55f23b0ae)

**On the “Launch an Instance” screen**
* Name your  server “your_name ELK Server”

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6519dd81-d268-4e62-98bd-e6e31a0a7dc8)

* Select Quick Start Ubuntu as the OS Image

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d1c75894-1487-42ef-b9b1-2d71b767aff4)

* Select t2.medium as the Instance Type

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fede9d45-9439-417d-a225-fa6f316ade71)

**Important: Key Pair (login)**

* Choose “Create new key pair”

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4658db1e-e6b3-49e9-8c98-593af80540f0)

* Key pair name: yourname-elk-key

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/75e095e5-9d88-4081-9a8d-be87c2804a8b)

* Type: RSA

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/643e0eac-7b7a-4c98-a248-5c07af00ea01)

* Format: .pem

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d0dd1e24-8cf9-4e2e-9dc1-4dc990fd31e7)

**Click Create Key Pair and it should Download to your computer** 

> This file is like a password - you will need access to it to log into your server- please keep track of it!

**Network Settings:**

* Create security group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d305e14d-2330-4e3d-8dd1-13c9d45947fe)

* Check Allow SSH Traffic from anywhere 0.0.0.0/0

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dfb1982f-78cb-4910-9cf0-960ef53c4f2a)

* Check Allow HTTPS Traffic from Internet

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ca0e2372-9e85-4a53-bfcc-c46e318d2f80)

* Check Allow HTTP Traffic From Internet

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5c6647f5-3d42-444b-b33c-1ed4240a56b4)

* Leave defaults for “Configure Storage” and Advanced Details”


**Configure Storage --> update it to 30GB**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/355e35b6-4eaa-4ac5-b0d5-add67e484968)

**Launch the Instance at the bottom of the page** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/733f06db-c1e8-4fa3-b6ed-9d4719ecec8a)

> you should see a green bar saying success with your instance
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1e7f26fa-3fa3-4383-9a85-6c862dd1a7c9) 
> 
> You should see your instance running! ---> 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d508ed98-5cba-4162-ba94-23aaa6c0f790)

























