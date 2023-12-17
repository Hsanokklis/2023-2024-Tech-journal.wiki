## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 44.203.77.137`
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

Auditbeat is another Elastic Beat - and is a lightweight shipper that you can install on your servers to audit the activities of users and processes on your Linux systems. You can also use Auditbeat to detect changes to critical files, like binaries and configuration files, and identify potential security policy violations.

`lightweight shipper`

* a component that is used to collect and ship logs or audit data to Elasticsearch for analysis and visualization

***  

_For this lab, instead of having Auditbeat outputting directly to Elasticsearch, you will configure to output to Logstash which will then send to Elasticsearch._

### Pre-Lab: Add first-pipeline.conf to logstash service startup

**In Lab 4-1, you were running logstash in a terminal window (and it may still be running if you just moved on from Lab 4-1)**

**To have logstash read your config file at startup, it needs to be copied to the /etc/logstash/conf.d directory**

* `cp` your `first-pipeline.conf` file to `/etc/logstash/conf.d`
  * logstash will include any files with *.conf in that folder  (and therefore start the tcp/5044 beats listener)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3fcab8e4-8af2-4a2d-b940-78f718fe974a)

* If logstash is still running in a terminal, the CTRL-C to stop
* use `sudo systemctl start logstash`

## Lab 

**Step 1: Installing auditbeat** 

* sudo apt-get install auditbeat

**Step 2: Configuring auditbeat for logstash** 

* edit the /etc/auditbeat.yml file to
   * **Comment** out the Elasticsearch output (output.elasticsearch and hosts lines)
   * **Uncomment** the Logstash output (output.logstash and update hosts line to have your server IP)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e6a4c74-014c-4fad-a316-123552595f44)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/de1e7ac9-86d9-4140-937d-b810dd3ac0e5)

**Step 3: Build the auditbeat index in Elasticsearch**
 
A connection to Elasticsearch is required to build the index. As logstash is the enabled output, you need to temporarily disable that output and enable Elasticsearch by using the `-E` option from the command line.

* `auditbeat setup --index-management -E output.logstash.enabled=false -E 'output.elasticsearch.hosts=["your_ip_address:9200"]'`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/61b480be-75ed-4d38-a027-cdef9d1f9c36)

**Step 4: Load the Auditbeat Dashboards in Kibana**

* To load dashboards when the Logstash output is enabled, you need to temporarily disable the Logstash output and enable Elasticsearch.

````
auditbeat setup -e \
  -E output.logstash.enabled=false \
  -E output.elasticsearch.hosts=['your_ip_address:9200'] \
  -E output.elasticsearch.username=auditbeat_internal \
  -E setup.kibana.host=your_ip_address:5601
````
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e36e19c-0b71-4f79-8aca-a2537289505d)

**Step 5: Start the Auditbeat service** 

* `sudo systemctl start auditbeat` 

> TROUBLESHOOTING: My Auditbeat was failing to start upon sudo systemctl start auditbeat. 
> 
> I ran `sudo auditbeat test config` to check if the configuration was correct, and it said that there were no outputs defined in the config file (which was weird since I defined the logstash output the day before while I was working on this). 
> 
> I realized that I only left the hosts line uncommneted so I uncommented the 2 lines above as well.
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d02a8985-73ef-47e3-897e-b41b683941e7)
>
> I ran the config command again and it said that the hosts I put could not be mapped to. I commneted out the middle line and starting auditbeat worked! 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6c6c4d74-ad2d-4bbd-9329-14fd4db9098d)
> 
> **So once I changed that it worked!**


**Step 6: Create some events** 
* cd to `/etc`
* create a new file using nano

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/787caaed-d941-4e64-a73a-faa73d632904)

**Step 7: View the process and file info in Kibana** 

> TROUBLESHOOTING: The auditbeat data was till not showing up in Kibana
> 
> I ran the command ` auditbeat test output` to check that I can actually use the output in the config file and I got an error 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c68181a2-97eb-4856-aa2a-8e93717e7f1a)
> 
> I went into the logstash sample config file and input the host 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d794f906-96e4-4a54-85cf-ed773b9e12b4)
> 
> The problem ended up being that I didn't define my private IP host in my first-pipeline.conf file because I had copy pasted from the lab and forgot to add that back in.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5c4d3714-09f1-4836-93cd-6213f7a740dc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6be811a9-374d-408f-b869-eeea23e81dda)

_I made a file called `feet.txt` and it shows up in the logs!_

### **`Submit Screenshot of the file creation in the logs`**

**Step 8: Find the info directly in Elasticsearch**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1d7db60a-5ccf-4503-9043-8ba6aaaf6177)

### **`Submit Screenshot of searching in elasticserach`**

**Step 9: Generate some other actions and submit screenshots**

* Add user `greg`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/50cdb363-9721-4d55-b7ab-b3c4a7568b9e)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/248b3f3e-b9ff-4b17-a217-8205a181f5aa)


* cat /etc/passwd

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c665194b-9a98-419a-a5b6-c3577f3ac575)








  











