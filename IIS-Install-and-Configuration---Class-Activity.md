## Copy and Start-up WinSrv01-Base.ova VM

* Download at https://drive.google.com/file/d/1r7xFvOEYl-TS-F1XVT95TGyaCk2wV9r7/view?usp=sharing
* Open VMware Workstation 
    * Navigate to Open WinSrv01-Base1.ova 
    * Import it 
* Launch VM in VMWare Workstation 
   * check for bridged networking w/4G RAM 
* Login as `sec260:2616`

##  Install IIS on Windows Server

* In **Server Manager** 
   * select **Dashboard** 
   * click configure the local server **Add roles and features** 
* In **Add Roles and Features Wizard** 
   * on the **Before you begin** page, click **next** 
* On the **Select Installation Type** page 
  * Select **Role-based or Feature-based installation** and click **Next** 
* On the **Select Server Roles** page, select **Web Server(IIS)** 
* Make sure **Include Management Tool** option is checked 
     * click **Add Features** 
     * click **next** 
* On the **Select Features** page notice the preselected features, and then click **next** 
* On the **Web Server Role (IIS)** page, click **next** 
* On the **Select Role Services** page, note the preselected role services, and then click **next** 
* Click **Install** which will build a **static-content** web server 
* On the **Installation Progress** page, confirm that your installation of the Web Server (IIS) role and required role services completed successfully, and then click **Close**.
* To verify that IIS installed successfully, enter the following into a web browser on your Windows 10 Workstation:
   * `http://<IP_Address_of_your_Windows_server >`
   * you should see the IIS welcome page


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/67469ca9-6473-4b19-8220-d925c912cb62)








