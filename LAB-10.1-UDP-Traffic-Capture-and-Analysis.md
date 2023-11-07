**Objective:** Analyze traffic captures to decode UDP headers and observe UDP network communications.

### Lab Steps:

* On your Windows 10 Workstation, start a traffic capture on your wired connection (Ethernet)
* Perform some nslookups on different web servers

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/14146f55-1a14-4243-ae8e-5b15a4d42beb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/24c02f00-6292-464d-aeb0-c4481c58435b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8a01725-b28c-42c1-8dcb-3c4e12bdb144)

* run `ipconfig /renew` to renew your IP address lease

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c3a8c781-7e89-419f-875c-9df93616875e)

* Stop the capture

* Enter "UDP" in the display filter:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a660d268-726f-4184-b67b-07380cb6c789)

   * Find the DNS packets for your nslookup _These are short "request/response"_ 

**Submit Screenshot of UDP header in a DNS request with source and destination UDP ports visible**

* DNS request for www.obeygiant.com

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3b04c64f-2757-4b0f-b150-e26825a4c34f)

* UDP header (src port: 61817 and des port: 53)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/401b84ab-93b6-4c98-ab06-468e58193bce)

**Submit Screenshot of UDP header in a DHCP request with source and destination UDP ports visible**

_Find the DHCP Request packet associated with your lease renewal_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3dec9893-6026-4150-8bf1-6748b64912ee)

* UDP header (src port: 68 and des port: 67)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e15a7d07-1aa6-4a98-a698-054de3a9ad2c)

### Network Time Protocol Example

* Start a new capture
*  From command prompt, you will use the w32tm command to query a remote "time" server

`w32tm /stripchart /computer:time.nist.gov /samples:5`

> This command will compare (stripchart) your workstation's time with that of the NIST server 5 (samples) times

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fd932e28-c6ad-4d57-a0bf-c6b95142255e)

* Stop capture and analyze the NTP (Network Time Protocol Packets)

> NTP is another example of a "request/response" protocol using the low overhead of UDP

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8b37e444-469a-4681-b930-f66fdd4bcceb)

**Submit Screenshot of UDP header in a NTP request with source and destination UDP ports visible**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b64ca2e-4e16-4911-8887-95a04a4c382d)

* UDP header (src port: 51609 and des port: 123) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e55f563a-e93a-425c-827a-2f510c6ea8b4)









