> The Public IPv4 address will change every new session. `Current IPv4 address in use: 34.201.114.142`
> 
> Private IPv4 address is : `172.31.87.23`
> 
> When next login your system make sure to start everything again
> * Start in this order: Elasticsearch, Logstash, Kibana


## Step 1: Using API to create Indices and Add Documents

> Indexing is the process of adding data to Elasticsearch. This is because when you feed data into Elasticsearch the data is placed into [Apache Lucene](https://lucene.apache.org/core/)

_Imagine you have some log data or configuration files with the following info:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/045f35c8-189f-4107-bf20-eca41f76134c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/55409e08-36d9-4557-9637-a2df4392c663)

_We can use the API to create a indices for that!_

### View the current indexes in your Elasticsearch installation (replace localhost with your IP):

`curl -XGET '172.31.87.23:9200/_cat/indices?v&pretty'`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f61e6ab-d121-4dda-a262-4be94fd16e06)

> * There should be a bunch of system created ones that start with a leading `"."`
> * And you should see the Logstash index we created the other day! 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5ebf3fb9-52ea-41e8-98fb-a9aa7f9ab507)

**Use curl as in the following examples to create HTTP packets to send POSTS and PUTS to Elasticsearch service**

** Create "app" index and add the user `John` with `id=4`** 

````
curl -X PUT 'localhost:9200/app/users/4' -H 'Content-Type: application/json' -d '
{
  "id": 4,
  "username": "john",
  "last_login": "2023-01-25 12:34:56"
}
'
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6a7923a6-2edd-4d63-a1bd-b82225a45934)

* replace the localhost with the private IP of your server 
* `-H` specifies a HTTP header, in this case setting the content `-type` to `JSON` 
* `-d` is the body of the message which you should remember from studying HTTP contains parameters and values sent to the server 
* Uses `PUT` as the id is specified 
* `app` is the index which will be created if it does not exist 
* `users` is the **type** of document

**Should get a response like:**

````
{"_index":"app","_type":"users","_id":"4","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":0,"_primary_term":1}
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bba8eb06-4631-4ed3-acde-4ca11112cdd4)


### Create the “logs” index and add an entry for a log in by John













