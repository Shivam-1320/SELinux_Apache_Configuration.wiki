# AppArmor and Apache Configuration on Ubuntu

###  Step 1: Install AppArmor on Ubuntu

1. Update the package list:

   `sudo apt update`

2. Install SELinux core packages:

   ` sudo apt install apparmor apparmor-utils`

3. Check if AppArmor is Enabled


   `sudo aa-status`

   
    ![image](https://github.com/user-attachments/assets/960bf4f3-2874-4138-b280-77fc22973c68)



4. Reboot the system:

   `sudo reboot`

5. After reboot, check status:
   
   `sudo aa-status`
   

6. Disable SELinux (if installed)

   > go this directory `sudo nano /etc/selinux/config `  ** SELINUX=disabled**



### Step 2: Install Apache2 Web Server

1. Install Apache2:

   `sudo apt install apache2 -y`

2. Verify Apache is running:

    `sudo systemctl status apache2`

    
     ![image](https://github.com/user-attachments/assets/080ecd64-b996-41a7-9082-3418bb1e3ec3)


### Step 3: Make Sure AppArmor is Active at Boot

1. Edit your GRUB config:

   `sudo nano /etc/default/grub`

 Find this line  GRUB_CMDLINE_LINUX=""

 And change it to: GRUB_CMDLINE_LINUX="apparmor=1 security=apparmor"

![image](https://github.com/user-attachments/assets/b15f3cc9-c3a7-4fb7-a046-e00aa926c184)





`Reboot`



> Check you are able to access your web-server on your default port 80

  
![image](https://github.com/user-attachments/assets/a8b145de-de8f-4393-8142-964f8f1e87f8)



###  4. Test Denied Access on Port 81

1.  Edit Apache Port Config:

  `sudo nano /etc/apache2/ports.conf`

   
![image](https://github.com/user-attachments/assets/964db982-f7a9-4e1d-b340-dfd94cb553d6)

2.  Restart Apache:
  
   `sudo systemctl restart apache2.service`

 The result is somehting like this because of enforcing mode you are not able to start service 

![image](https://github.com/user-attachments/assets/83f82b11-de48-4d2b-a58a-e500f14ece75)



  