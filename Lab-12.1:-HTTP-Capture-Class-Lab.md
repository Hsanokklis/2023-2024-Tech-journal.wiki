## **Objective:** Decode basic HTTP Request and Response using Wireshark


### Capture 1: 

* Open Wireshark on your Computer 

* Start a Wireshark capture on the active network interface 

* From your Windows 10 workstation - open a new incognito window and connect to  http://jasonoreeves.com/test.html

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e8e81de-a28b-429e-b315-ba5decf0363b)

* After the page loads, stop the capture and filter for traffic containing the IP address 162.241.216.188

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d2b76f25-29c0-4366-a283-0390eb048b50)

* Find the 3 packets of the TCP handshake between your workstation and your server.

**SUBMIT: Insert screenshot(s) of the handshake packets into a document.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c49eac1c-bf99-44fe-a2c2-85b506a5ede1)

* Find the packet from the client requesting the test.html page 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f06c2fed-3d40-4a02-bae1-dd3809d5db53)

**SUBMIT: Insert screenshot(s) of the request packet into the document and
write out the first line of the request (aka the Start Line)** 

* Find the response packet from the server that actually contains the HTML page (body of response packet).

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/84591007-8a2d-473a-88a0-338716a31609)

**SUBMIT: Insert a screenshot of that packet into the document** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d33f2db4-4efe-4814-8091-36c24fbd345c)

**SUBMIT: Answer the following question: What is the secret word in the document?** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/28d4469f-da44-4e4c-9c1f-e2a52844dc90)








