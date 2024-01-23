### Changing the Port Apache is listening on via the config file 

* Go to `# vi /etc/httpd/conf/httpd.conf` 
* change from port 80 to port 8008 
* `systemctl restart httpd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/363cb916-5aab-486d-9914-7ce44b0712fc)

### Adding 8008 to TCP on the firewall 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/236f1a57-c227-4c32-9409-555fd02811b8)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c164ad83-d554-40f4-b2fa-1ecf2212c153)

_I removed 80/tcp just for good measure_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3d952a65-fe04-46c7-a18b-301f5b28e371)


Web page working on port 8008 

> I had to specify the port when looking it up in the browser because the browser will automatically default to port 80 because it doesn't know what port you are looking to use. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/562a2c6e-cca2-4387-8a5f-c4f5ef57de3d)



