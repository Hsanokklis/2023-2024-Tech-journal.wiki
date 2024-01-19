> ### Lab Specifications
> We are using `rocky` for this lab
> 

## **HTTPD on CentOS**

**Check for Connection**

Type `ip addr` to see if you have an IP - write down IP for later. `ping -c1 google.com` for good measure.

* IP address: 10.0.17.23/24

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53a55bda-6581-4329-a8d2-aa2855b7c123)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/43756dac-605a-4eff-b033-71b19a891958)

**Set-up Apache/HTTPD**

* Install Apache/httpd with: `yum install -y httpd`
* You need to allow http through the firewall: `firewall-cmd --permanent --add-port=80/tcp`
* Reload firewall config: `firewall-cmd --reload`
*  Verify that firewall is open: `firewall-cmd --query-port=80/tcp` (should report "yes")
* Start the httpd service: `systemctl start httpd`
 Let's check the current Apache status: `systemctl status httpd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce33db42-16db-492d-8fe2-a36fba98603c)

**Testing your server**

* On the web server, let's curl it: `curl http://Your_IP_Here | grep "Test Page"`   \

* Start your Kali VM
* Open a web browser
* Navigate to URL "[http://Your_IP_Here"Links to an external site.](http://your_ip_here"/) 

### Deliverable-1: Submit Screen Capture of curl's command's output

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0bab8c94-ac04-4a90-8091-db3565c0295e)

### Deliverable-2: Submit screen capture of Apache Test Page

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bda98e9e-b7d5-4eef-a21e-b1c3de444027)













 


