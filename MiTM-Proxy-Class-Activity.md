> ### **Objective:** Intercept an Encrypted Session to understand how attacks against the human protocol can lead to breaches
> 
> ### **Note:** This is not an attack on the SSL/TLS protocols.  It is an attack on the host (e.g. malicious code) or an attack against a user (e.g. social engineering, carelessness, etc.).  Also, organizations may deploy SSL/TLS proxies to filter traffic, as well.
> 
> MITMProxy is a tool that is used to demonstrate MITM attacks, particularly with SSL/TLS.  MITMProxy works by intercepting all HTTP and HTTPS requests and makes the request on behalf of the client and returns the results. 
>
> Since it is able to intercept the HTTPS request, it has the ability to decrypt the communication channel and use its own SSL/TLS method to retrieve the website.  The time after the decryption occurs leaves the data open to an attack, such as simply sniffing the data for sensitive information or even modifying the data in transit.  MITMProxy is able to stop an SSL/TLS connection, allow inspection of the data and then modify it before it passes it on to the intended server.
> 
> Commercial Proxies work the exact same way.  This allows the anti-virus and other intrusion detection software to drop malicious traffic before it gets back to the client within an organization.

## Configure MitmProxy to intercept all web traffic.  Configure Chrome Web Browser to use the attacking host as a proxy

### Run the Proxy with no options in Kali VM 

* `mitmproxy`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9163539d-32d3-4eee-869d-8d2d3a3e71ff)


>  You will see a screen which has no contents, but a [0] at the bottom left and "?:help [*:8080] at the bottom right on a blue bar. 
> 
> NOTE: You can change the port if you want by checking the switches shown in the 'help' output from the command you ran earlier (./mitmproxy -h).
> 
> KALI - Notes: may need to update mitmproxy with: `easy_install --upgrade pip`  and then  `pip install mitmproxy`

### Configure Windows 10 to use Kali as the proxy

* Start chrome with security options disabled 
   * Create a `.bat` file and start chrome using this file 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6ee6d299-cd5a-4dd9-b06b-7e42a2c2bdaa)

* Go to settings 
* Type Proxy 
* Choose change proxy settings 
* Check "Use Proxy Server" 
* Enter IP address of your **Kali VM** and port **8080**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3a43e8c5-848c-411f-88e1-be584f577de7)

> **NOTE:** This process is being done manually for the purposes of demonstration of this lab.  However, malicious software can modify the configuration files for Firefox etc. and inject their own Proxies IP address.

**In Chrome,** browse to a site like http://burlingtoncityarts.org . Watch the MITMProxy screen in Kali.  Notice how you can see all traffic.  That is how a standard proxy works.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/76e83dd7-be4c-485c-954d-d7c052bb9595)

## **Intercept and View HTTPS Traffic**

* In Chrome - Browse to https://login.comcast.net/login - you should receive some certificate errors - and after last weeks lab you should know why!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0312e4a3-3491-4603-8001-e4adbb94492c)

**Why is a certificate error displayed? (sentence or two)** 

* The browser doesn't recognize the Certificate Authority of the Certificate since its the mitmproxy that we are using, so it says that the certificate is invalid.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/608ab4c1-1586-481d-a9cb-f7039a1370bf)

**Malware can also add CA's to the certificate store - so:** 
* Browse to [http://mitm.itLinks to an external site.](http://mitm.it/)
* Click on the Windows icon (read the instructions first)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/704426c8-9458-42db-ba49-1c9bbc5c5ac0)


> Note: if the site doesn't link, then View Source to view the raw HTML & it's relative reference. 

* Click on the .p12 file to install the MiTM Proxy CA cert

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb70c906-ae68-4820-b27f-4835c779a203)

* Important: Make sure to change the Certificate Store during the certificate import. Select Trusted Root Certification Authorities.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c3690c29-341a-484e-b45f-4addda4b55f0)


### **Browse to https://wikipedia.org - You should not receive any certificate warnings** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b9c6abc-ffe2-42e3-b63d-fdfeca158a6c)

**Why are was Wikipedia now able to load with no cert warnings?**
* Wikipedia was able to run with no cert warning because we added the mitmproxy to Trust Root Certification Authorities so now the browser recognizes the CA and says that the certificate is valid. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1149dcf7-7e1c-4528-b7f0-92210c8ac6df)

> View the Kali mitmproxy window. You can now see GET's and other traffic that would be encrypted in a traffic capture.
> (You can now continue with secure Chrome - instead of the one you have started with .bat file)

### Search for Champlain College in Wikipedia

###  Review the MitmProxy output and find a request that shows the search for Champlain College.  

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/af3446ad-e1ff-4729-9027-3dbc67118cab)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f63ce0d-f8a2-4784-bbe3-dcf755131dc9)


### Capture a username and password

> Go to any encrypted login page on the Windows VM.  You should be able to find the POST packet in the MITM Proxy Window on Kali.  Go into the details and you should see the user/pass. Post screenshot of the clear text password.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fcecb68e-9362-4592-97a3-ec3cf7da078a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e64fdbb0-cf17-41c7-a7ab-97cf138f74c0)

## Configure MITMProxy to modify the Victim’s network traffic in real-time.

> By default MITMProxy is a **"confidentiality"** attack because the attacker is able to view information that is not intended for them to see. 
> 
> An **“availability”** attack would be performed if the attacker shuts down the proxy - in this case stops MITMProxy.  This prevents your partner from accessing the Internet because the proxy is no longer available.
> 
> A particularly dangerous type of attack is the **modification (integrity)** of data.  MITMProxy supports modifying data on the fly.  That means modifying data in transit.  MITMProxy can stop a connection, allow you to view it, and then arbitrarily modify data.  This is what SSL is supposed to protect you against, right?

* on KALI type type `q` and answer yes to quit mitmproxy 
* Restart mitmproxy with command 
    * `sudo mitmproxy --map-remote "|https://champlain.edu|https://uvm.edu"
* type https://champlain.edu in your web browser

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/210f47ed-65a4-4d32-89a8-a5df02b582b9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ed3c7331-4cbe-41d1-8eed-4336ac506575)


_Champlain.edu query_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dcace7cc-f796-4bab-8a1e-8cb4688b3e42)

_uvm.edu results_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/45918a44-0329-40bf-bef2-e7d94ed986f0)

### Perform your own site replacement with terms and sites of your choosing! 


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b391e6b0-a5a8-48e4-9be0-bc6c63f4830a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0377e821-9fa9-4091-a353-1353962c1b8c)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fca22cbf-cc89-474e-bfb5-31f9646aef67)

_whitehouse.gov query_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/51cec8a4-f734-412b-870f-ce9bb5ed8cef)

## Identify one reason a malicious actor might use the MITM replacement?

A malicious actor might use the MITM replacement to attempt to gain credentials. They might send a link to a target that looks similar to a trusted URL they use regularly such as their bank. The attacker might change the URL slightly and create a fake web interface. The user might then input their credentials and the malicious actors would be able to see them via the MITM Proxy. 

































































