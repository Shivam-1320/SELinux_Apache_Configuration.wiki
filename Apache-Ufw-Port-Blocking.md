### To block all ports except 80 (HTTP) and 443 (HTTPS) on Apache using UFW (Uncomplicated Firewall) on Ubuntu,

### step 1. Install Apache2 Web Server


1. Install Apache2:

   `sudo apt install apache2 -y`

2. Verify Apache is running:

    `sudo systemctl status apache2`

    
     ![image](https://github.com/user-attachments/assets/080ecd64-b996-41a7-9082-3418bb1e3ec3)

3. To check if your system is listening on ports 80 (HTTP)

   `sudo ss -tuln | grep :80`
   
    ![image](https://github.com/user-attachments/assets/cdf4b779-136e-4b0a-abfc-916cb9f2c587)

4 To block all ports except 80 (HTTP) and 443 (HTTPS) on Apache using UFW

 : step 1 Allow Only Ports 80 and 443 

  `sudo ufw allow 80/tcp`
  `sudo ufw allow 443/tcp`


 Step 2: Deny Everything Else by Default

   `sudo ufw default deny incoming`
   `sudo ufw default allow outgoing`

![image](https://github.com/user-attachments/assets/36e8c61b-1c74-4c44-a24c-dff20b3c196c)


 Step 3: Enable UFW (if not already enabled)

     `sudo ufw enable`
    ` sudo ufw reload `



> Check you are able to access your web-server on your default port 80

  
![image](https://github.com/user-attachments/assets/a8b145de-de8f-4393-8142-964f8f1e87f8)


***



##  Step 5: Test Blocking with Apache on Port 81

1. Edit Apache config to listen on port 81 (for testing):

  ` sudo nano /etc/apache2/ports.conf`

  ![image](https://github.com/user-attachments/assets/cdad2ce7-5ce2-448c-9adf-0c0a65b21ca0)

  Add: Listen 81 

2. Chnage default apache VirtualHost port also 

  `sudo vim /etc/apache2/sites-available/000-default.conf` 


![image](https://github.com/user-attachments/assets/41a65d02-5e37-4c71-b912-294cb6343faa)

3. sudo sysytemctl restart apache2.service 

4. Now check your web server listening on port 81 

  `sudo ss -tuln | grep :81`

![image](https://github.com/user-attachments/assets/71bfe5a5-6915-45b7-9d50-3b792547e2f3)

5. now restart your apache service 

  `sudo sysytemctl restart apache2.service`

6. now Test with curl or browser:

![image](https://github.com/user-attachments/assets/1f8eafc4-387e-45e2-ba67-8f60a7453471)


If UFW is working properly, and you test from a different machine, the connection on port 81 should be blocked.

From localhost, it may still respond (UFW doesn't block localhost by default).

It should timeout or say Connection refused, confirming UFW blocked it.
















   


  
