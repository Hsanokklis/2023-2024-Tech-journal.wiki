## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 35.173.187.32`
> 
> to access your instance `ssh -i hannelore-elk-key.pem ubuntu@public key`
> 
> Private IPv4 address is : `172.31.87.23`
> 
> When next login your system make sure to start everything again
> * Start in this order: Elasticsearch, Logstash, Kibana

## Helpful Vocab!

Metricbeat is a **lightweight shipper** that you can install on your servers to periodically collect metrics from the operating system and from services running on the server. Metricbeat takes the metrics and statistics that it collects and ships them to the output that you specify, such as  Logstash - or as we will do in this lab, directly to Elasticsearch. 

Specifically, we will have Metricbeat ship metrics from System and Apache to Elasticsearch and then we can view in Kibana.

**Lightweight shipper:** 
* ur mom

## Step 1: Lab Prep

**Install Apache2 on the Ubuntu server** 

_We can use this as another service to get metrics from and view in Kiana_ 

* `sudo apt install apache2` 
* `sudo systemctl start apache2` 

_browse to your server on port 80 - you should see the default Apache page_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7031cc97-e26a-4662-9f26-4e5045799477)

**Check your date/time on your Ubuntu server** 
* `timedatectl` to make sure your timezone and time is correct (use `timedatectl` to adjust if needed) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0c7b836c-c0b8-483c-85b0-5d18cc77cc88)

## Step 2: Installing Beats 

The various shippers belonging to the Beats family can be installed in exactly the same way as we installed the other Elastic Stack components.

**Install Metricbeat** 
* `sudo apt-get install metricbeat`

## Step 3: Configure Metricbeat 

> The metricbeat config file is `metricbeat.yml`.  It should be in `/etc/metricbeat`

**Edit `metricbeat.yml`** 
* In the Kibana section -->  
   * uncomment hosts 
   * change localhost to the IP of your ELK server 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/735f90d0-5085-4341-a791-670fb8f20bf1)

* In the Output-Elasticsearch section --> 
   * change the localhost to the IP of your ELK server 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c4afe752-c0ad-407c-957d-
3912ced8ed51)

**Metricbeat uses modules to collect metrics.** Each module defines the basic logic for collecting data from a specific service.  In our lab, we will use **"system"** which collects basic system metrics (like uptime, cpu...) and apache which collects metrics on the apache service

* `sudo metricbeat modules list|more` 
   * will show all the supported modules.  You should see that "system" is enabled by default
* `sudo metricbeat modules enable apache`
   *  will also enable the Apache module
* `sudo metricbeat test config -e`
   *  shows you config info and output should end with **"Config OK"**






























