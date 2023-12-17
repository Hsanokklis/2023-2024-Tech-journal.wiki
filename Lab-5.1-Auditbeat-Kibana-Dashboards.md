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

## Lab Prep 

1. Access AWS Console and make sure Instance is running
2. SSH into instance - and
   * Start elasticsearch
   * Start Logstash
   * Start Kibana
   * Start Auditbeat
3. Make sure that you can access Kibana and see some data from Auditbeat




