# SELinux and Apache Configuration on Ubuntu

###  Step 1: Install SELinux on Ubuntu

1. Update the package list:

   `sudo apt update`

2. Install SELinux core packages:

   ` sudo apt install selinux-basics selinux-policy-default auditd -y`

   ![image](https://github.com/user-attachments/assets/f10cda4f-372b-4686-bf0a-9f8db60783ca)


3. Activate SELinux:

   `sudo selinux-activate`

   ![image](https://github.com/user-attachments/assets/684ab964-81d5-4e8d-a403-c0ea397c01da)


4. Reboot the system:

   `sudo reboot`

5. After reboot, check SELinux status:
   
   `sestatus`
   
    
    ![image](https://github.com/user-attachments/assets/70fd359d-ad1e-4da1-9027-6738f9f8a8b5)


 >  Expected output:

6.  (Optional) Set SELinux to enforcing mode:

    `sudo setenforce 1`

### Step 2: Install Apache2 Web Server

1. Install Apache2:

   `sudo apt install apache2 -y`

2. Verify Apache is running:

    `sudo systemctl status apache2`

    
     ![image](https://github.com/user-attachments/assets/080ecd64-b996-41a7-9082-3418bb1e3ec3)


### Step 3: Configure SELinux to Allow Apache Only on Ports 80 and 443

1. Check current allowed ports for Apache:

    `sudo semanage port -l | grep http_port_t`

    ![image](https://github.com/user-attachments/assets/522cd7d1-85fe-41cb-9a35-f559786086fa)

>  Remove Other Ports from SELinux for Apache  ` sudo semanage port -d -t http_port_t -p tcp 81`

  ** You can repeat this for any unwanted ports**

> Check you are able to access your web-server on your default port 80

  
![image](https://github.com/user-attachments/assets/a8b145de-de8f-4393-8142-964f8f1e87f8)



###  4. Test Denied Access on Port 81

1.  Edit Apache Port Config:

  `sudo nano /etc/apache2/ports.conf`

   
![image](https://github.com/user-attachments/assets/964db982-f7a9-4e1d-b340-dfd94cb553d6)

2.  Restart Apache:
  
   `sudo systemctl restart apache2.service`

3. Now check your apache server is listening on port 81 
 
   ![image](https://github.com/user-attachments/assets/03bca72e-9683-48da-b94a-cf4fbf7a3a53)


  