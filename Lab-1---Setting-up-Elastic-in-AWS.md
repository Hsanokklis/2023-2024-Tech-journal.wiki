> The Public IPv4 address will change every new session. `Current IPv4 address in use: 54.173.196.221`
> 
> Private IPv4 address is : `172.31.87.23`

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

https://awsacademy.instructure.com/courses/60764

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

### Step 3: SSH to your server (in powershell) 

`ssh -i hannelore-elk-key.pem ubuntu@44.211.164.113` 

> the public ip might change the next time I open the instance 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb9383cc-e5ac-4caf-8c73-7a20e294310f)

**Update Security Group (aka firewall) for Elastic** 

* Final prep step - in the AWS EC2 Console - find the security group attached to your instances

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/db7b9318-c8c9-4790-8777-e4054ba7923c)

* Update the security group to allow the Elasticsearch and Kibana ports
  * Edit Inbound Rules for the Security Group assigned to your ubuntu Server

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae2c8536-c54f-4e7f-8efe-ed31e2176839)

  * Add Custom TCP port 5601 with source Any IPv4 (this is Kibana)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5a3cfdc3-b37d-4fd7-9da9-827bf0095a50)

  * Add Custom TCP port 9200 with source Any IPv4 (this is Elasticsearch)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ba0ccd96-5d2f-4a2b-8006-3c4924e15dbc)

_This message should pop up once you edit your security rules_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2c5bec4d-053b-4751-b200-fd7b7712bb0c)

# Part 2: Building the ELK Stack 

## Installing Elasticsearch  

> From SSH on your Ubuntu server 

**First, you need to add Elastic’s signing key so that the downloaded package can be verified (skip this step if you’ve already installed packages from Elastic):** 

> you need to do cd to the downloads folder so that it can find the key 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b2d2c47-375d-4f3c-bce8-f1eeb3e7cafb)

_Connected to Ubuntu!_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9c09b795-37bd-4082-9a47-0d21c1451dba)

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8dffa8e6-8983-42e4-a7bd-c7797970fb79)

**For Debian based OS's like Ubuntu, we need to then install the apt-transport-https package:** 

`sudo apt-get update`

`sudo apt-get install apt-transport-https`

**The next step is to add the repository definition to your system (one line command)** 

`echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6904828b-ab7c-42fd-a239-c1d990f37b25)

**To install a version of Elasticsearch that contains only features licensed under Apache 2.0 (aka OSS Elasticsearch) (again, one line command):**

`echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d51c3d6a-2a2a-4b5e-868a-18a76ef4721a)

**All that’s left to do is to update your repositories and install Elasticsearch:**

`sudo apt-get update`

`sudo apt-get install elasticsearch`

> Elasticsearch configurations are done using a configuration file that allows you to configure general settings (e.g. node name), as well as network settings (e.g. host and port), where data is stored, memory, log files, and more.

**For our example, since we are installing Elasticsearch in AWS,  it is a good best practice to bind Elasticsearch to the private IP (like 172.31.something):** 

> sudo apt install micro (actually being able to read the text editor) 

`sudo micro /etc/elasticsearch/elasticsearch.yml`

**Edit the file to uncomment the following in the Network section (delete # for those lines).  For <PrivateIP> use the Private IP of your AWS server
network.host:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1ed6425a-cd00-422e-977e-8bd2b7e61665)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b16db6ed-b601-4c6b-9fa0-46aec5786295)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0119ac95-4a1a-4032-9381-74618caaa94b)

`sudo service elasticsearch start`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e9460b20-d26f-4666-ad3b-61fa0454e597)

**To confirm that everything is working as expected, use curl to port 9200 on your server:** 

curl http://your_private_ip:9200/

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5037f9e-8a15-492b-b511-5b97129f59cf)

## Step 2: Installing Logstash

**Logstash requires Java 8 or Java 11 to run so we will start the process of setting up Logstash with:**

`sudo apt-get install default-jre`

**Verify java is installed:**

`java -version`

**With output something like:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c1782dd6-45b0-4ef3-bda5-6d2080cff20c)

**Since we already defined the Elastice repository, all we have to do to install Logstash is run:**

`sudo apt-get install logstash`

_**Before you run Logstash, you will need to configure a data pipeline.**_ 

###  Step 3: Create a Data Pipeline

**`3.1 Download Sample data`**

We will use some sample data to send data from logstash to elasticsearch (aka “shipping” data). For the purpose of this lab, there is some sample data containing Apache access logs.

**It can be download from:** https://raw.githubusercontent.com/agoldstein333/Files/main/apache-daily-access.log

_Download it using “wget” on your Ubuntu server. `Wget` is a command to retrieve files via http when there is no gui/browser._

**Make a directory for your data** 
* `mkdir /logstash 

**cd into that directory** 
* `cd /logstash` 

**use wget to download the data to that directory** 
* `wget https://raw.githubusercontent.com/agoldstein333/Files/main/apache-daily-access.log`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ddc9b802-77d3-4ae5-a96a-df8c37fe4223)

**Change owner/group of that directory to the “logstash” user** 
* `sudo chown -R logstash /logstash`
* `sudo chgrp -R logstash /logstash`


> **TROUBLESHOOTING:** I kept getting the error saying that the user logstash could not be found. So I trouble shooted to try and figure out if the logstash user actually exsisted.
> 
> First I made sure the package was installed with `apt list --installed | grep logstash` and it was indeed installed. 
> 
>![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fde83ce2-0b6b-4499-9bd6-d5901d0934ec)
> 
> I attemped to make a new user with `sudo adduser logstash` and the system told me there was already a user with that name. 
> 
> Then I checked `cat /etc/passwd` to see if logstash was there
> 
> I ended up taking out the / when specifying the file path and it work! I think I made the directory wrong. I then removed the directory and then remade it the correct way so it matched lab instructions.

**Permissions changed:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d82cdc02-8052-4fdf-8e6e-f3886dac8599)

**`3.2 Create Logstash Configuration File`**

Next, create a  Logstash configuration file to ingest the sample apache logs and output to elasticsearch

**The new file will be `/etc/logstash/conf.d/apache-01.conf`**

`sudo nano /etc/logstash/conf.d/apache-01.conf`

**Enter the following Logstash configuration _(NOTE - this file is in YAML format and indentation matters)_ AND**
* Make sure to change the path to the location of your data file (probably something like: `/logstash/apache-daily-access.log`)
* Make sure to change the elasticsearch IP to the Private IP of your server

````
input {
  file {
    path => "your_data_file"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
  date {
    match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
  geoip {
    source => "clientip"
  }
}
output {
  elasticsearch { 
  #stdout {}
    hosts => ["your_private_ip:9200"] 
  }
}
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/85c67c0b-7ace-4bd3-a833-410b02dd52af)

**`3.3 Test Configuration File`** 

**Before starting Logstash - test the configuration file to make sure there are no errors/issues.  You can do this by running logstash from the command line:**

`sudo /usr/share/logstash/bin/logstash --config.test_and_exit -f /etc/logstash/conf.d/apache-01.conf`

_Validation message at the end of the output_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/55247f99-0b99-4160-8bcc-ab08254bcb86)

**`3.4 Start Logstash`**

**If all goes well, start Logstash with:**

`sudo service logstash start`

**If it works, a new Logstash index will be created in Elasticsearch**

You can directly call the Elasticsearch api with curl using `GET /_cat/indices` to see if the index was created:

_Private IP is 172.31.87.23_

`curl http://your_private_ip:9200/_cat/indices?v`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/94a1c3ca-159f-4445-b32c-4d3a932f92b1)

> TROUBLESHOOTING: This command wasn't working. It kept saying that the connection timed out. Here is what I did to solve this: 
> * I rebooted the instance 
> * I restarted my computer 
> * I checked to see if both logstash and elasticserach were installed with `apt list --installed | grep logstash` and `apt list --installed | grep elasticsearch`
> * I then checked the status of elasticsearch with `systemctl status elasticseach` and it said it was dead so here was the problem 
> * I ran `systemctl start elasticserach` and we were back in business baby!

**If the “doc.count” is zero, wait a few minutes and check again as it can take a bit for the data to be indexed**

> If it stays at 0, there is likely an issue with importing the apache log file.  
> 
> It could be:
> * Incorrect path in your config file
> * Incorrect permissions on the apache log sample file

***Once the document count is showing up, you can again use curl and the elasticsearch api (GET /_search) to see the data - replacing “your_index” with the name of your index - something like `logstash-2023.08.13-000001`**

_your_index should be logstash-2023.11.14-000001_

_make sure to change the IP address to your private IP which is 172.31.87.23_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c8212e69-d382-412a-827e-0b83b2ae2cd4)


`curl http://172.31.83.57:9200/logstash-2023.11.14-000001/_search?pretty=true`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9c11966-1c83-4446-83a8-c3bd4ce0c80b)


You should now see the log data in semi-structured/JSON form - like:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c4bd1960-996f-4b2b-ad3e-8946d7905586)

````
"_index" : "logstash-2023.08.13-000001",
        "_type" : "_doc",
        "_id" : "INK88IkBHSuKG7wH-wyZ",
        "_score" : 1.0,
        "_source" : {
          "response" : "200",
          "httpversion" : "1.1",
          "agent" : "\"Mozilla/5.0 (Windows NT 5.1) AppleWebKit/535.11 (KHTML, like Gecko) Chrome/17.0.963.46 Safari/535.11\"",
          "request" : "/category/software",
          "bytes" : "111",
          "geoip" : {
            "location" : {
              "lon" : -43.0811,
              "lat" : -22.9201
            },
            "region_code" : "RJ",
            "longitude" : -43.0811,
            "continent_code" : "SA",
            "latitude" : -22.9201,
            "country_code3" : "BR",
            "timezone" : "America/Sao_Paulo",
            "city_name" : "Rio de Janeiro",
            "region_name" : "Rio de Janeiro",
            "country_name" : "Brazil",
            "ip" : "200.222.44.110",
            "postal_code" : "24000",
            "country_code2" : "BR"
          },
          "auth" : "-",
          "host" : "ip-172-31-83-57",
          "ident" : "-",
          "@version" : "1",
          "@timestamp" : "2022-11-30T17:22:20.000Z",
          "referrer" : "\"http://www.google.com/search?ie=UTF-8&q=google&sclient=psy-ab&q=Software&oq=Software&aq=f&aqi=g-vL1&aql=&pbx=1&bav=on.2,or.r_gc.r_pw.r_qf.,cf.osb&biw=2401&bih=503\"",
          "timestamp" : "30/Nov/2022:17:22:20 +0000",
          "verb" : "GET",
          "path" : "/logstash/sample-data",
          "message" : "200.222.44.110 - - [30/Nov/2022:17:22:20 +0000] \"GET /category/software HTTP/1.1\" 200 111 \"http://www.google.com/search?ie=UTF-8&q=google&sclient=psy-ab&q=Software&oq=Software&aq=f&a
qi=g-vL1&aql=&pbx=1&bav=on.2,or.r_gc.r_pw.r_qf.,cf.osb&biw=2401&bih=503\" \"Mozilla/5.0 (Windows NT 5.1) AppleWebKit/535.11 (KHTML, like Gecko) Chrome/17.0.963.46 Safari/535.11\"",
          "clientip" : "200.222.44.110"
        }
````

## Step 4: Kibana

**Use a simple apt command to install Kibana:**

`sudo apt-get install kibana`

**Open up the Kibana configuration file with vim or nano at: /etc/kibana/kibana.yml, and make sure you have the following configurations defined - replace <YourPrivateIP> with the IP of your Ubuntu system.**

`sudo micro /etc/kibana.yml`

````
server.port: 5601
server.host: '<YourPrivateIP>'
elasticsearch.hosts: ["http://<YourPrivateIP>:9200"]
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5669082-2b5e-4855-82d5-4c1d52e27650)


**Start Kibana with:**

`sudo service kibana start`

> NOTE: It might take a few minutes for Kibana to actually start - even though it says the service is running

**Open up Kibana in your laptop/workstation browser with: http://Public_IP_of_Ubuntu:5601. You will be presented with the Kibana home page.**

`http://54.173.196.221:5601`

> TROUBLESHOOTING: my kibana website was not connecting. Here are the steps I took: 
> * I checked to see if Kibana, logstash and elasticsearch were all on and running (and they were) 
> * I checked the logs of kibana to see if it actually was running with `sudo tail -f /var/log/kibana/kibana.log and I got this error message: 
>   * `{"type":"log","@timestamp":"2023-11-14T15:31:51+00:00","tags":["error","elasticsearch-service"],"pid":1460,"message":"Unable to retrieve version information from Elasticsearch nodes. connect ECONNREFUSED 127.0.0.1:9200"}`
> 
> _ By this message I figured there was an issue in the configuration file so I went back with `sudo micro /etc/kibana/kibana.yml_ 
> 
> Turns out I didn't uncomment the alterations I made with the private IP address, so kibana could not find elasticsearch and thus was not able to connect in the web browser. 
> 
> _The colorful lines are the ones that I got rid of the comments_ 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f565c7e0-ea2a-48b5-bd7c-447c4941ad3f)

> You can also see the server status by going to http://YourPublicIP:5601/status

**`4.2 Add an Index Pattern to display to Logstash Index`**

**In Kibana, click the 3 horizontal lines in the upper left to open the left navigation pane**

Go to `Stack Management → Kibana -> Index Patterns - select “Create Index Pattern”`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/91844c89-5b6f-4a8b-a367-6ac1fcf8804e)

**Enter “logstash-*” as the index pattern, and in the next step select @timestamp as your Time Filter field.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/75661786-80dd-4ba6-ae86-0b0c85e80ee6)

**Hit Create index pattern, and you are ready to analyze the data.**

**`4.3 Use Kibana to query data`**

**In the Navigation Menu (3 lines) Go to the `Analytics- Discover tab`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fde3b567-e0c3-4edd-97b3-19ef9a00536f)

**Use the time filter in the Upper Right to find a time window that includes the Apache Log data.  (In testing, the file I downloaded went back to November 2022)**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e49b668-d7b3-4f46-a03e-170ac05e8a5e)

**`4.4 Query the Data`**

**Explore the data and some of the key-value pairs that are in the documents.  Notice that not all documents have all the same attributes - but there is consistency in the key name where the data is present.**

> Also note the GeoIP data - this was added as part of the logstash processing.  Using a GeoIP database, it looked up the location of the Client_IP address from the original data.


## Deliverable: Use the Search Bar in the upper left and make 3 different queries using the keys in the data 

**Searching for users with the country code `AR` (Argentina)**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e8df3a50-c8ea-4f9b-91ac-849394cb5dbc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/31f152e2-24d8-465d-83fc-df1c91660940)

_Link to search for country codes: https://www.nationsonline.org/oneworld/country_code_list.htm_

**Searching for a googlebot from the US**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/330f8ad3-d085-426d-b486-0add611e15a3)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0bf4b4ab-c1eb-4a5e-8804-e9ada2120f41)


**Searching for requests that are 126 bytes**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f7dba5eb-7d69-47c5-9589-14a7fe1c0024)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29057187-f8d8-4050-b24f-edfe7542c203)


> Links for reference: 
> * https://www.elastic.co/guide/en/beats/packetbeat/current/kibana-queries-filters.html
> * https://www.elastic.co/guide/en/kibana/current/document-explorer.html


**Screenshot of Discover Window showing Apache logs through logstash**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d2de7349-fd7e-4ba3-875e-d07254779741)



























































































































































