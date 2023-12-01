**Objective:** Explore the different HTTP Response Status Codes and the scenarios which trigger them

**Goals:**

* Identify the distinct causes and differentiation between 4XX Status Codes
* Recognize the cause and purpose of 3XX Status Codes

## Pre-Lab Activity 

**We will be using telnet to connect to a web server and retrieve pages from the command line.**

* `telnet jasonoreeves.com 80`
* Type in `GET /test.html HTTP/1.1` _It might be blind typing_ 
* hit enter 
* enter `HOST:jasonoreeves.com` 
* hit enter twice

_Here is the HTML file that is returned!!!_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/70ed63b2-7178-4da4-a9d7-f29ba5cbaf62)

## Lab Instructions

**HTTP Status Codes** ---> https://umbraco.com/knowledge-base/http-status-codes/

**Status Code 404: Resource Not Found**

`GET /GinterIsTheBest.html HTTP/1.1`

_This resource does not exist on the server, so I got the response code NOT FOUND since the server can't find_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b6c16b8-373c-420d-bb7a-b9e9b5cb406e)

**Status Code 400: Bad request**

`GET test.html HTTP/1.1` 

_I made the syntax incorrect in the GET request by putting `test.html` instead of `/test.html`_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c7864c8d-927d-4732-a7de-d4ec791c2bd7)

Link used: 

https://www.dreamhost.com/blog/400-bad-request-error/#:~:text=The%20400%20Bad%20Request%20error%20is%20a%20client%2Dside%20HTTP,cookies%2C%20or%20conflicting%20browser%20extensions.

**Status Code 401: Unauthorized**

I do not have the authorization to access this resource

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e81ea61a-2692-4bc6-8872-7d710791e51a)

**Status Code 403: Forbidden**

_I don't have access to this resource_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6820981c-b0cb-412e-9dab-4ecf9701cd32)

**Perform some traffic captures of HTTP sessions using your browser - refresh pages- load new pages etc. Look for any 3xx errors you can find**

_ From the http://burlingtoncityarts.org and http://apache.org website I got a `HTTP/1.1 301 Moved Permanently` error_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/731cdf79-ee68-4d4b-903c-6cd19f3d7d03)

_burlingtoncityarts.org_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9190ca1c-85cd-4579-adcd-4f24091edf1e)

_apache.org_ 








