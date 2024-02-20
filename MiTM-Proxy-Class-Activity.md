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
* Choose open your computer's proxy settings 
* Check "Use Proxy Server" 
* Enter IP address of your **Kali VM** and port **8080**




