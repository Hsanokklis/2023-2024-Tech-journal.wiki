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

**Find the server certificate in the packet**

_Can you find all the information that you found when clicking the lock?_ 

**Post details about the certificate** 
* Validity Date 
* Certificate Authority 
* Public key




 
