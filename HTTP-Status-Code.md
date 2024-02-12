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
 
## Trigger a 404 Error 

There are a few different ways to trigger a 404 error: 

* Type in the URL incorrectly 
* Request a resources that has been deleted or moved 

_In this example I simply deleted one character from the URL to make it an incorrect domain and was able to get a 404 error._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f728603e-111c-43c3-8a67-326c71f73e15)

_In the network tab below you can see the 404 status code in the Header of the HTTP response._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/25938b09-f91d-48ef-a756-ffc2d085b48d)

_Link: https://www.udacity.com/blog/2021/03/creating-an-html-404-error-web-page.html_








