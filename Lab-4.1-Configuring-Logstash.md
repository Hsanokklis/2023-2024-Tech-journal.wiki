## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 54.90.47.13`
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


## Lab-Prep 

For now, we will stop filebeat, metricbeat, and logstash on your test system

* sudo systemctl stop filebeat
* sudo systemctl stop metricbeat
* sudo systemctl stop logstash

It also seems we might need some more memory in our AWS instances as we add to our Elastic stack server

* Power off/Stop your server
* From the AWS Console - Change the Instance Type to t2-Large

> _How to change instance_ 
> * Go to Instance state 
> * Choose `stop` 
> * Actions ---> Instance settings ---> Change instance type

* Restart your server/instance and you should be in good shape!

## Step 1: Configuring a Basic Pipeline




