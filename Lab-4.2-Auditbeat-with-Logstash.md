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

`Logstash pipeline`

A Logstash pipeline has two required elements, `input` and `output`, and one optional element, `filter`. The input plugins consume data from a source, the filter plugins modify the data as you specify, and the output plugins write the data to a destination.



