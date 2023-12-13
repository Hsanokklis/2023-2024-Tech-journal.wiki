## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 3.83.14.248`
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

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/16c7f006-3de1-443a-9562-fcf488456034)

* `sudo metricbeat modules enable apache`
   *  will also enable the Apache module
* `sudo metricbeat test config -e`
   *  shows you config info and output should end with **"Config OK"**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/81732394-47c5-4a3d-8234-feb92778e83d)


**Use Metricbeat `setup` command to load the recommended index template for writing to Elasticsearch and deploy the sample dashboards for visualizing the data in Kibana.**

* `sudo metricbeat setup -e`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ef34d691-d61f-4cca-bf75-ebeae678fc3a)


## Step 4: Starting Metricbeat

**Start metricbeat** 
* `sudo service metricbeat start` 

In the side navigation, click **Discover**. To see the Metricbeat data **make sure the predefined metricbeat-* index pattern is selected.** You should see logs from the Metricbeat Agent showing up.

### **`SUBMIT Screenshot of metricbeat data`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/62155dd5-8ed1-4db5-8d26-86c46398b7f5)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/deff007f-6f8a-4f34-b4d3-b857f533becd)

**In the side navigation, click Dashboard** 
* A number of defined Metricbeat Dashboards are available
* Find `[Metricbeat System] Overview ECS` - it should provide an overview of the system status

### **`Submit a screenshot`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a54392fc-1c9a-48a7-8515-067bcbd934e7)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/75767037-fd33-49ab-af1b-fe0764d9e0f0)


* Change Dashboard to `[Metricbeat Apache] Overview ECS` - it provides info on Apache

### **`Submit a screenshot`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5f2604b3-2ec7-4f7b-9910-c3315398cab7)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e85dacc-b77b-449d-9da3-c0b27846dfda)

## Step 5: Metricbeat Analysis 

**Go back to Discover and view the Metricbeat logs** 
* Expand some of the entries and look at the metrics being provided 

### **`Find a "system" entry and make note of a metric that could be valuable to monitor and the value listed`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8cdb398b-44ac-4e1d-a190-077c9099e636)

> `system.cpu.nice.norm.pct` metricbeat query is querying for the percentage of CPU time spent on processes with a "nice" priority, and the value is normalized, meaning it is adjusted to a common scale for easier comparison.

### **Find an "apache" entry and make note of a metric that could be valuable to monitor and the value listed`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e7e1efd-6922-49a5-b91a-3602ab9fa41f)

> _The Metricbeat query `apache.status.hostname:*` is used to filter and retrieve metrics related to Apache HTTP Server's status, specifically targeting metrics associated with a specific hostname._
> 
> _`apache.status.hostname:*` is looking for Apache server status metrics without restricting the search to a specific hostname. It aims to collect information about the performance and status of Apache servers across all available hostnames._

**Click on the Search bar and start typing "system" to find the system metric you identified above.**

* Create a search filter that displays log results for that metric

**`Submit Screenshot`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8cdb398b-44ac-4e1d-a190-077c9099e636)


**Click on the Search bar and start typing "apache" to find the apache metric you identified above.**

* Create a search filter that displays log results for that metric

**`Submit Screenshot`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e7e1efd-6922-49a5-b91a-3602ab9fa41f)





























































