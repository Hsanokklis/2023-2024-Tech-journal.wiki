> Understanding Certificates is very important when working with modern web services.

### Go to HTTPS site in a browser and click the lock to get the certificate information. 

* In chrome go to developer mode and go to `security` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dabd635a-8488-4429-87c5-f20616166b9f)

**What server was the certificate assigned to?**

* typeracer.com

> This can be found under "common name" in the certificate 

**What is the validity date of the cert?**

* Saturday March 24th 2024 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ec8f01f8-86d2-4620-a807-ca202409e5b6)

**What is the Certificate Authority for the certificate?**

* Google Trust Services LLC 

> This can be found as the "issuer" of the certificate 

**Can you find the public key?**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37e33b08-c034-42c0-a6da-d618581c4bb5)

### Use Wireshark to capture connections to a HTTPS site 

**Describe the packet exchange for the HTTPS negotiation - how many packets, what order....** 

When looking at TLS packets in Wireshark, you are not able to view the certificate with TLS v3 since encryption starts before the certificate is assigned. Whereas with TLS v2 packets, the certificate is assigned before the encryption so the you can see its contents in the packets. 

**You can see the exchange in the HTTPS negotiation below:**

**Packet 1:** Server Hello

**Packet 2:** Certificate, Server key exchange, server done

**Packet 3:** Client key exchange, Change cipher spec, Encrypted Handshake message

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a605f67b-1c8f-4214-bfb7-46781506657d)


**Find the server certificate in the packet**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b1e8df41-2b67-4ce5-95d0-afefcd8f4b14)

_Can you find all the information that you found when clicking the lock?_ 

**Post details about the certificate** 

* Validity Date 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8bde47af-1b1f-4599-ab67-7387d0d52a07)

* Certificate Authority 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0aa76a9-0c9e-4e1b-b0ab-e472f7e23654)

* Public key

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3ce26084-e8de-4ea4-bf07-38ff9d58a79f)




 
