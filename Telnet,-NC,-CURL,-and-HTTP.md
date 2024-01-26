**Use telnet to connect to your web server and retrieve a web page**
* `yum install telnet`
* You will have to manually type the HTTP Message Request Start Line
* Take a screen shot showing the text html you received from the server


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a7db429a-7bcc-4b23-958b-0c7558d0822b)

> TROUBLESHOOTING: putting / in front of the something means its a directory, I was writing GET /about/aboutme.html/ and the / at the end of the request was telling the server that it was a directory so it wasn't retrieving the page correctly. 

I tried retrieving the webpage with just `GET /about/aboutme.html` and it worked because security is no Bueno. It worked the second time without connecting to the host because we already connected once so it didn't need the host again (because of the lack security). 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e12e663d-e796-4d4c-86de-48f7a1571f7c)



