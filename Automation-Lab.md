![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e64f30e-6a4d-4dc5-a1d9-cf7b8f9d3324)

### Initial Setup

_You have 3 new Linux hosts in your environment, so let’s configure them similarly as you’ve done with previous new Linux hosts. For each system, make your named sudo user with the exact same name and password on each. Also, these are stand-alone hosts, and thus do not need to be joined to your AD domain._

* 10.0.5.70 (clone01-hannelore)
* 10.0.5.71 (clone02-hannelore)
* 10.0.5.72 (clone03-hannelore)

**Steps for Initial Configuration:**

1. Power the clones on
2. Change adapter to LAN
3. Login with `user: root` and `pw: Ch@mpl@1n!22`
4. Do these steps to add a user: 
   * `adduser hannelore`
   * `passwd hannelore`
   * `usermod -aG wheel hannelore`
5. Change the system hostnames in `nmtui` to `clone01-hannelore` (it will change based on the clone)
6. Configure network settings in `nmtui` ---> 

> **clone01-hannelore** 
> * Ipv4 address: `10.0.5.70/24` 
> * Default gateway: `10.0.5.2`
> * DNS Server: `10.0.5.6` 

> **clone02-hannelore** 
> * Ipv4 address: `10.0.5.71/24` 
> * Default gateway: `10.0.5.2`
> * DNS Server: `10.0.5.6` 

> **clone03-hannelore** 
> * Ipv4 address: `10.0.5.72/24` 
> * Default gateway: `10.0.5.2`
> * DNS Server: `10.0.5.6` 

7. reboot the systems 
8. Make a A/PTR record for all 3 clones in `ad02-hannelore` in the DNS manager 







 


