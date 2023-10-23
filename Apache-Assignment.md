![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c30dcd0c-f335-41da-8e29-c052b32994c1)

### Conduct and experiment similar to the one below where the first search http://web01-yourname/?test=1 (this will be successful and easy to find in the logs) is followed by an http request to a non-existent resource http://web01-yourname/totallyexist.html.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a469ad7-b3de-4e43-9a83-4486edd88dff)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e7806521-9af6-4a17-9dfd-107f0a0a6f2e)

## Deliverable 1.  Provide a similar screenshot to the one below:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/90f7f565-3997-4c2b-9f9b-790800447c6f)

## Deliverable 2.  Research the Apache Logging Format. For each of YOUR log entries that reflect the first successful (?test) and then an unsuccessful URL (totallyexist.html) attempts, fill out a table similar to the one below.

_Here are the logs_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/539e334e-43de-43c3-bcc1-329244d62868)

**/?test=1 access log**

`10.0.5.150 - - [23/Oct/2023:10:56:43 -0400] "GET /?test=1 HTTP/1.1" 304 - "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Safari/537.36"`

**/totallyexist.html error log** 

`10.0.5.150 - - [23/Oct/2023:13:42:27 -0400] "GET /totallyexist.html HTTP/1.1" 404 215 "-" "Mozilla/5.0 (Windows NT 10.0; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Safari/537.36"`

### Reserach

**Apache Logging basics** 

The Apache Log records events handled by the Apache Web server, including requests from other computers, responses sent by Apache, and actions internal to the Apache server. 

**Access Log** 
 
The access log contains information about requests coming into the `web server`. This information can include: 

* what pages people are viewing 
* success status of requests 
* how long the server took to respond 

_Here is an example of an access Apache log:_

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

`500` 
* This is the HTTP status code returned by the server. 
   - Normally `500` indicates an internal server error 

`17`
* This is the size of the response in bytes 

`Apache-HttpClient/4.2.6 (java 1.5)` 
* This is the User-Agent header sent by the client which provides information about the client's software and version. 

**Error Log**

The Error log contains information about errors the web server encountered when processing requests, such as missing files. It can also include diagnostic information about the server itself. 

_Here is an example of an error Apache log:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/35efb6e9-e625-4ce9-81d5-5fd120a09ee5)

`[Thu Mar 13 19:04:13 2014]`
* This part indicates the timestamp when the error occurred 

`[error]` 
* This part indicates the log level or log type 

`[client 50.0.134.125]` 
* This part provides information about the client that triggered the error 

`File does not exist:` 
* This part of the log is a message/description of the error 

`/var/www/favicon.ico` 
* This part indicates the path to the file or resource that the client was trying to access but couldn't find  


**Log Locations** 

By default, Apache stores access and error logs in separate files on the server (the location depends on your OS). 

**LogLevel Directive** 

The LogLevel directive determines the minimum severity level of events logged to a specific destination. The serverity level represents how important the event is and can range from: 

`Emerg` 

* Logs emergency messages. 
   - These are the most critical messages, indicating that the server is in serious trouble. 

`alert` 

* Logs alert messages.
   - These indicate conditions that should be corrected immediately such as when the server is unable to continue reading. 

`crit` 

* Logs critical messages. 
   - These are critical conditions that typically requires immediate attention

`error` 

* Logs error messages. 
   - These are significant problems but are less severe than critical conditions. 

`warn` 

* logs warning messages.  
  - These are warnings or situations that may not be errors but should be reviewed

`notice`

* logs notice messages 
   - These are events that are noteworthy but not necessarily problematic. 

`info`

* logs informational messages 
   - These messages provide general information about the server's operations  

`debug`

* Logs debug messages 
   - These are detailed debugging messages and are typically used for troubleshooting and development purposes. 

**LogFormat Directive**

Controls the layout and formatting of log events. Apache uses `Common Log Format` (CLF) by default you can change fields in a log if you like. 

### **Log Format Fields** 

There are 11 Log fields that provide information in an Apache log entry: 

### `Client IP Address`
* This is the IP address of the client that made the request

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/94ebbd70-93e5-40f2-a554-8bf27e3fcf26)

### `Remote User Identity` or `Remote User` 
* The username of the  user who made the HTTP request to the server 
   - Used to record the authenticated user's identity when HTTP authentication is in place
   - In practice `Remote User` is not often used/not available. 
   - The `Remote User Identity` below is represented with a hyphen `-`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee2b6f41-bf04-4ad7-be16-a383dc40cd79)


### `Authenticated User Identity` 
* Represents the remote users identity 
  - is not often used/not available    
  - Represented with a hyphen `-` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/359dab06-42ad-4577-9c0f-4a8cf31c6e0d)


### `Timestamp` 
* Indicates when the request was made 
  - Includes the day of the week, month, day of the month, time and timezone (-0400) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/edb52528-8e15-42da-9007-d2f24fccc5ff)


### `Request Line` 
* This includes the request method i.e (HTTP, GET, POST) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a4dca023-e72d-417e-84cc-930bfe973ecd)

### `Status Code` 
* Indicates the results of the servers processing the request 
 - For example `404` means `Not Found` meaning that the requested resource was not found on the server. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2b58a1a4-5ef2-48c4-8fe6-6420b00fa547)

### `Response Size` 
* Indicates the size of the response in bytes 
  - the length of the content sent by the server in response to the request 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b4bc506a-8909-4e55-afae-ecf689fbef04)


### `Referer` 
* Indicates the URL of the page that referred the client to the current page. 
 - represented by a hyphen `-` when field is not present

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3f62a917-bc6d-4478-a86f-654d3f4a0cba)


### `User-Agent` 
* A string sent by the client's browser or application 
   - Typically identifies the clients software, version, and platform 
   - provides info about the clients browser and OS. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/430c8707-8fc1-4208-b2cd-06dd3ff145a8)

### `Forwarded For` 
* An option field that may indicate the original client's IP address when requests are made through proxy servers. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/15086c3f-be42-4414-9bee-44006ff27406)

### `Server Name`
* Represents the hostname or IP addresses of the server that received the request 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a43f26af-4d4e-4421-84c8-fbb9d0802d33)

## Final table for the assignment

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bcb21d94-98c5-48cf-927e-b013da25166f)

_Links used:_ 

* _https://www.crowdstrike.com/guides/apache-logging/_
* _https://www.loggly.com/ultimate-guide/apache-logging-basics/_
* _https://www.sumologic.com/blog/apache-access-log/_









 




 

