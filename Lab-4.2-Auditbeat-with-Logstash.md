## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 3.89.90.137`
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

**Step 4: Load the Auditbeat Dashboards in Kibana**

**Step 5: Start the Auditbeat service** 

**Step 6: Create some events** 

**Step 7: View the process and file info in Kibana** 

**Step 8: Find the info directly in Elasticsearch**

**Step 9: Generate the options below and submit screenshots**




  











