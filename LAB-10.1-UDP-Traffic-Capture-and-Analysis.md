**Objective:** Analyze traffic captures to decode UDP headers and observe UDP network communications.

### Lab Steps:

1. On your Windows 10 Workstation, start a traffic capture on your wired connection (Ethernet)
1. Perform some nslookups on different web servers

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/14146f55-1a14-4243-ae8e-5b15a4d42beb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/24c02f00-6292-464d-aeb0-c4481c58435b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8a01725-b28c-42c1-8dcb-3c4e12bdb144)

1. run `ipconfig /renew` to renew your IP address lease

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c3a8c781-7e89-419f-875c-9df93616875e)

1. Stop the capture

1. Enter "UDP" in the display filter:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a660d268-726f-4184-b67b-07380cb6c789)

   * Find the DNS packets for your nslookup _These are short "request/response"_ 

**Submit Screenshot of UDP header in a DNS request with source and destination UDP ports visible**