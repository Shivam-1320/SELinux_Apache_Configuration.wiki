# SELinux on AlmaLinux

###  Step 1: Install Apache on AlmaLinux

 `sudo dnf install httpd -y`
 
 `sudo systemctl enable --now httpd`

 ### Step 2: Ensure SELinux is Enforcing

**SELinux is installed and set to enforcing by default in AlmaLinux.**

 
 `sestatus `     _Output should say "Current mode: enforcing"_

  
  ![image](https://github.com/user-attachments/assets/f5d451b9-54b6-4017-9fe1-1edb007c9b27)


***


 **SKIP THIS PART IF SELNIX MODE SHOW ENFORCING **


If not enforcing:

 `sudo setenforce 1`     _this command change selinux in enforcing mood_ 

make change permanent you add edit config file with this command 

`sudo sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config`

if you want to learn in detail about SElinux > https://www.server-world.info/en/note?os=AlmaLinux_9&p=selinux&f=1


***


### Step 3: Set SELinux Booleans and Contexts

_Make sure port 80 , 443 is include_   `sudo semanage port -l | grep http_port_t`

  ![image](https://github.com/user-attachments/assets/0f430f78-44f9-419a-89d4-43a70fe30eaa)

**Warning** - You can only remove ports that were added manually. You cannot delete default ports defined by SELinux policies



***

#  Testing 

Now check you web server is listening on port 80 and you are able to acces your web server 

`sudo ss -tuln | grep :80`  _for check your port 80 is listening _


![image](https://github.com/user-attachments/assets/9cdaf38e-04fe-4b50-8033-74907afc12f5)

**Now Test SELinux BLOCKS custom port**

Edit this apache file  `sudo vim /etc/httpd/conf/httpd.conf`

Change the listening port 80 to 85

![image](https://github.com/user-attachments/assets/0e7f571a-9ff7-41d1-9174-2a37f316953a)

Reload Apache   `sudo systemctl restart httpd`


Apache will fail to start:  because of SELinux 

![image](https://github.com/user-attachments/assets/ba8ac11d-ae16-4adf-8a8c-7e0b3fa8a21f)

Your apache server in stop listening on another port because of selinux policy

![image](https://github.com/user-attachments/assets/b746a56f-6bb4-4fc5-b101-9ffd9d07d2f8)


To make sure it's happened because of selinux check log 

`sudo sealert -a /var/log/audit/audit.log`

![image](https://github.com/user-attachments/assets/adc2ec7f-da3f-4b84-9589-fff1942e31be)




***

Bonus - if you want to demonstrate this in your own setup here is the iso file of AlmaLinux Link = https://repo.almalinux.org/almalinux/9.5/isos/x86_64/AlmaLinux-9.5-x86_64-boot.iso








 