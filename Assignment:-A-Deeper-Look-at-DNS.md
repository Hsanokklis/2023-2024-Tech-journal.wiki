![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d9e6fa1b-291e-4493-accc-cbae012c6eda)

**Log off and login to wks01 again as a named domain admin user, and install Wireshark on WKS01.**


### Capture DNS Traffic

* Open Wireshark 

* Open elevated CMD

* release any cached DNS records with ipconfig /flushdns

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/07a28621-173c-422f-9a0b-8c3ba2df9c08)

* Ping a non-existent site hannelore_abc.edu

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/79aac494-c4f1-4668-b3ab-d750269b22c0)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2cf2797f-20fd-461e-bb8e-ddaf0888068a)

* Ping an existing local host fw01-hannelore

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/131ebd97-861e-446c-9641-c8ba915d1531)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5c91d1e-eacb-4370-8bab-0f81e2bc9a51)

* Ping and existing site champlain.edu

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fc1dcce9-df97-49a2-a97e-48a5d97a8057)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/710cf20b-2b72-4062-a1bb-bad79055eea3)

* Successful capture of all 4 labs

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/71508062-61ea-4883-b103-8bd00f9f60d7)

### In your capture, what are the destination IP addresses, ports and protocols for DNS traffic?

Destination IP address: 10.0.5.5 (the ad01 DNS server we set up)  


### Perform some basic research.  Does DNS ever use a protocol different than the one found in Deliverable 1?  If so, why?

DNS does not use other protocols. DNS is a protocol itself. 

### Figure out how to create a display filter showing only DNS traffic, provide a screenshot that shows at least six DNS packets.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3b4f3c6d-e946-4464-ad12-1744a2da017c)

### For use case 1, what are the authoritative name servers for the .edu top level domain?

* The authoritative name server is a.edu.servers.net

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2ca29e31-fe5d-42e5-8306-fec9296d6ec7)


### For use case 1, Provide a screenshot that shows the reply code from your .edu lookup (note this will be part of the flags field)

* The reply code says "no such name"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3e19e904-b315-4f1e-9d76-ebc3cd439d16)


### For use case 2, provide a screenshot showing the Answer's section of the DNS response for the fw01-yourname query.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8cf00ee8-b313-4013-805d-602ed27af9cd)

### For use case 3, what server responds to the DNS request for champlain.edu, & is it authoritative?

* No it is not authoritative 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/138fd6e5-7f74-4bcf-8e7d-77fe2ed3cccc)

* The ad01 server replies to the DNS request for champlain.edu  

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e54e372f-7b38-4bcf-8e8e-0e8a03ced2be)

### What are the different types of DNS Records?  Provide a brief description of each in your own words. There are dozens of DNS record types, so discuss the more common ones (< 10 of them) but more than (CNAME,A,PTR) discussed in class.

**CNAME record**

A canonical name DNS record points one domain name to another domain rather then pointing to an IP address. 

**NS record**

A nameserver DNS record tells applications where they can find the IP address for a domain. Name servers connect a domain to the actual server that hosts a site. 

**MX record**

A mail exchange DNS record shows where the emails for a certain domain should be routed to, essentially it routes emails to a mail server.  

**SOA record** 

A start of authority DNS record store administrative information about a domain such as the email address of the admin and when the domain was updated last. 

**TXT record** 

A text DNS record allows for the owner of a domain store text values within in. There are some services that use text records to verify the ownership of a domain. 

**SRV record** 

SRV records are used to identify what computers are hosting specific services. It is able to store the IP address and port for specific services. 

**CERT record** 

This record stores public key certificates in the DNS. 

**DCHID record** 

A DCHID record can be used and created by some servers/clients to store Dynamic Host Configuration Protocol(DHCP) Information.



















