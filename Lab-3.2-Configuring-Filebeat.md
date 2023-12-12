## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 3.83.14.248`
> 
> to access your instance `ssh -i hannelore-elk-key.pem ubuntu@public key`
> 
> Private IPv4 address is : `172.31.87.23`
> 
> When next login your system make sure to start everything again
> * Start in this order: Elasticsearch, Logstash, Kibana

## Helpful Vocab 

Filebeat is a **lightweight shipper** for forwarding and centralizing log data. Installed as an agent on your servers, Filebeat monitors the log files or locations that you specify, collects log events, and forwards them either to Elasticsearch or Logstash for indexing.  As with our Metricbeat lab - we will be forwarding them directly to Elasticsearch.

**Lightweight Shipper** 
* 

## Configure Filebeat 

* `sudo apt-get install filebeat` 

> The filebeat config file is `filebeat.yml`.  It should be in `/etc/filebeat`

**Edit `filebeat.yml`** 
* In the Kibana section -->  
   * uncomment hosts 
   * change localhost to the IP of your ELK server

* In the Output-Elasticsearch section --> 
   * change the localhost to the IP of your ELK server 

> Filebeat also uses modules. In this case, the modules will identify and send to data from logs for different services. In our lab, we will again use "system" which sends "system" logs from /var/log including auth.log and syslog. And "apache" which sends the Apache log data from /var/log/apache2Filebeat also uses modules. In this case, the modules will identify and send to data from logs for different services. In our lab, we will again use "system" which sends "system" logs from /var/log including auth.log and syslog. And "apache" which sends the Apache log data from /var/log/apache2
> * `sudo filebeat modules list` will show all the supported modules. 
> * `sudo filebeat modules enable` command to specify apache and system
> * `sudo filebeat test config -e` shows you config info and output should end with "Config OK"
> * `sudo filebeat setup -e` to load the recommended index template for writing to Elasticsearch and deploy the sample dashboards for visualizing the data in Kibana.
>  



