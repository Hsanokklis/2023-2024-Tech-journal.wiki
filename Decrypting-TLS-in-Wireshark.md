> If Wireshark knows the session key of a TLS session (the symmetric that gets created) it can decode encrypted TLS packets.
> 
> Systems can store these keys in a logfile if the **SSLKEYLOGFILE** environmental variable is set.  Some browsers (Chrome and Firefox) will look for this variable and store the keys there.

### Tell Windows to create the Log File

*  On your Windows VM, go to **system properties** --> **Environment Variables**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/603ed2d7-9329-417f-beaa-10c0f8d6ded6)

* Create a new **System** variable: 
   * variable name: `SSLKEYLOGFILE` 
   * variable value: `c:\users\champuser\sslkeylog.log 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4ac5f6b1-8c0c-4b19-86fe-e85c374df2e8)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6678688e-962b-42f2-ada4-f9cfd0f315e3)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ff86cd7a-d91f-4081-ad7f-da01fee45d4f)

> TROUBLESHOOTING: Once I created my variable, the log file was not created. To solve this I had to browse to an HTTPS site on a browser, since the purpose of the file is to log SSL connections. 

### Test Logging 

* Kill all running instances of any browser (if any)
* Open Chrome and go to any HTTPS website
* Look in Windows Explorer for logfile you created above
* Open in Notepad; you should see some key info recorded
* Do not go on to the next step until you see key data
* Close the .log file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ff4e2d9c-ad4f-449d-bac6-78a63c8f862d)

### Configure Wireshark

* Open up Wireshark > Edit > Preferences
* Click on Protocols and browse to TLS
* Under Pre Master Secret Log File - browse to the file you created above

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/43603198-7a7d-4013-bae4-50e43bf66fc3)

### Restart Wireshark
* Start a capture 
* Browse to **https://192.168.4.243** until you see its page display 
* stop capture 
* View results and filter on IP address above
* Can you find the GETs and Responses decrypted? Can you see the content? 

### Post a screenshot of the keys in your SSL KeyLog file and post a screenshot of decrypted SSL packet in Wireshark with the super secret phrase!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/469bad53-2de0-4d42-8e1c-2ec025c1a6b3)

> the log file contains the information for one connections. Once another connection is started it will be overridden with the new connection! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/af51a626-4ef2-4332-8102-6a8b57dd1f32)






























