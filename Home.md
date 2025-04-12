# SELinux and Apache Configuration on Ubuntu

###  Step 1: Install SELinux on Ubuntu

1. Update the package list:

   `sudo apt update`

2. Install SELinux core packages:

   ` sudo apt install selinux-basics selinux-policy-default auditd -y`

3. Activate SELinux:

   `sudo selinux-activate`

4. Reboot the system:

   `sudo reboot`

5. After reboot, check SELinux status:
   
   `sestatus`

 >  Expected output:

6.  (Optional) Set SELinux to enforcing mode:

    `sudo setenforce 1`

### Step 2: Install Apache2 Web Server

1. Install Apache2:

   `sudo apt install apache2 -y`

2. Verify Apache is running:

    `sudo systemctl status apache2`

### Step 3: Configure SELinux to Allow Apache Only on Ports 80 and 443

1. Check current allowed ports for Apache:

    `sudo semanage port -l | grep http_port_t`