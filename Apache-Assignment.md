![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c30dcd0c-f335-41da-8e29-c052b32994c1)

### Conduct and experiment similar to the one below where the first search http://web01-yourname/?test=1 (this will be successful and easy to find in the logs) is followed by an http request to a non-existent resource http://web01-yourname/totallyexist.html.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/34468cb1-0368-42b0-a443-e9e54ab67828)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e7806521-9af6-4a17-9dfd-107f0a0a6f2e)

## Deliverable 1.  Provide a similar screenshot to the one below:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fe656a39-4901-415d-afb8-ee1028be32f1)

## Deliverable 2.  Research the Apache Logging Format. For each of YOUR log entries that reflect the first successful (?test) and then an unsuccessful URL (totallyexist.html) attempts, fill out a table similar to the one below.

**Apache Logging basics** 

The Apache Log records events handled by the Apache Web server, including requests from other computers, responses sent by Apache, and actions internal to the Apache server. 

**Access Log** 

The access log contains information about requests coming into the `web server`. This information can include: 

* what pages people are viewing 
* success status of requests 
* how long the server took to respond 

_Here is an example of an access apache log:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd8d4107-a569-4be6-a760-3571f8a64dfe)

`10.185.248.71` 
* This is the IP address of the client that made the request

`[09/Jan/2015:19:12:06 +0000]`
* This is the timestamp indicating when the request was made 

`808840`
* This is the response time in microseconds, showing how long it took the server to process the request and generate the response. 

`GET /inventoryService/inventory/purchaseItem?userId=20253471&itemId=23434300 HTTP/1.1`
* This is the HTTP request line. 
* It contains: 
   - the HTTP method (GET) 
   - the requested URL path ("/inventoryService/inventory/purchaseItem?userId=20253471&itemId=23434300") 
   - the HTTP protocol version (HTTP/1.1) 



 

