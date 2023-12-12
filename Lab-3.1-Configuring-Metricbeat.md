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





