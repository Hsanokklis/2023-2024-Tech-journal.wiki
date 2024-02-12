> ## Lab
> 
> You are going to purposely "mess up" to trigger HTTP status messages 
> 
> Review HTTP Status Codes --> 
> * https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html
> * https://en.wikipedia.org/wiki/List_of_HTTP_status_codes

## HTTP Status Codes 

| **1XX Informational Response** | **2XX Successful** | **3XX Redirection**| **4XX Client Error** | 5XX Server Error | 
| ---| --- | --- | ---| --- | 
|`100 Continue`| `200 OK` | `301 Move permanently`| `400 Bad Request` | `500 Internal Server Error`| 
|`101 Switching Protocols`| `201 Created`| `304 Not Modified`| `401 Unauthorized`| `501 Not Implemented`| 
| `102 Processing`| `202 Accepted`|`306 Use Proxy`| `403 Forbbiden`|`502 Bad Gateway`|
| `103 Early Hints`| `204 No Content`| `308 Permanent Redirect` | `404 Not found`|` 503 Service Unavailable`|
 
## Trigger a `404 Not Found` Error 

There are a few different ways to trigger a 404 error: 

* Type in the URL incorrectly 
* Request a resources that has been deleted
* Request a page that has been moved to another URL and the redirection was done incorrectly. 

* Entering a domain that does not exist anymore

### Triggering the Error using CLI tools

I used telnet on port 80 to try and retrieve a resource from my webserver. The funny thing is this time I wasn't attempting to to get the error, but I just so happened to. Turns out that I spelt a file name incorrectly, as you can see in the explanation below so when I tried to retrieve the file with the correctly spelling the server could not find it. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/490bf8e2-7155-4975-a8d7-ed3f5ac69f43)

If you look closely you can see the reason this issue is cause is because I spelt **Detroit** wrong in the `aboutDetroit.html` file, so when I requested the resource the server didn't have a file that matched my request and sent back the `404 Not Found` HTTP status code. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d0ade648-fcea-4a61-b299-346da5709e7f)

### Triggering the Error in the web browser

_In this example I simply deleted one character from the URL to make it an incorrect domain and was able to get a 404 error._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f728603e-111c-43c3-8a67-326c71f73e15)

_In the network tab below you can see the 404 status code in the Header of the HTTP response._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/25938b09-f91d-48ef-a756-ffc2d085b48d)

_Link: https://www.udacity.com/blog/2021/03/creating-an-html-404-error-web-page.html_


## Trigger a `400 Bad Request` Error 

I used used telnet on port 80 to connect to my webserver and request a resource. I triggered the 400 error by typing `HTTP\1.1` instead of `HTTP/1.1` in my request. This was a bad request on the users end, and the server could not process the request since it was not the correct syntax. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/89eb4690-4f7e-4939-a7fe-fc2fe3694492)

> 400 vs 404
> 
> 400 errors have more to do with incorrect syntax of a request whereas 404 errors have correct syntax but the server cannot find the resource that was requested. 

_Link: https://www.siteground.com/kb/http-error-400/#:~:text=The%20part%20of%20this%20URL,%E2%80%9CBad%20Request%20400%E2%80%B3%20error._

## Trigger a `401 Unauthorized` request 

Use a browser and connect to `192.168.4.242` on port `8090`. You should see a login prompt. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2993eb28-ba3d-4c76-9640-9d085ea59b47)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b7719ba6-dbea-4007-9e2d-21dc6f136ea5).

Then using CLI tools, connect to `192.168.4.242` on port `8090`, you should be able to generate a 401 error. 

I used netcat to connect to the webserver and was able to get the 401 error 

`echo -ne 'HEAD / HTTP/1.1\r\nHost: 10.0.17.23 \r\n\r\n' | nc 192.168.4.242 8090`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1a40e2b9-7848-4bbd-8875-6cb583f4f331)

## Trigger a 403 Forbidden Error

Using CLI tools connect to `192.168.4.243` and request the file `/private/file.html`. You should receive a 403 error. 

I used telnet on port 80 to get the `403 forbidden error`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/47479e1e-7f45-4891-9d93-695f0dee87ca)

**Here is the example on a web-browser** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cbd2410d-a817-4218-951c-79cab3c571d7)

> `401 Unauthorized` vs `403 Forbidden`
> 
> 401 means that the user does not have the valid credentials to access the resource. Whereas the 403 error means that the users has valid credentials but lacks valid permissions. 
> 
> _Link: https://supertokens.com/blog/http-error-codes-401-vs-403_

















