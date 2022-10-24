# Lab Summary 
The goal of this assignment is to prepare for the mid-term assessment by planning out the different sections of the assessment and practicing skills that may not have been used so far in this course (review from other courses as well as new content).
# Useful Commands and Instructions 
The first aspect of preparing for the assessment was to backup the firewall configuration commands again and adding them to GitHub:
 
I ran the following on both firewalls via SSH from the MGMT box to pull the relevant commands (note that I reorganized them this time so that dependencies were met):
```
show configuration commands | grep -v "syslog\|ntp\|console\|config\|hw-id\|loopback\|conntrack"
``` 
Note in the command above that unlike in previous iterations, I didn't omit the login configuration--when rebuilding the firewall it's important to change the default password. 
 
## Setting up Nginx Web Server on Practice
After connecting the server to the DMZ and adding a sudo user, I networked the box to have internet connectivity, changed the hostname, and changed the default user password (see this process in [the Jump Box Lab](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab6.1:-Port-Forwarding-and-Jump-Boxes#the-jump-box)). Note that you may need to include the nameserver specification in the config in order to install, update, etc. (See the image below for reference): 

![screenshot01_10_23_2022](https://user-images.githubusercontent.com/71037439/197422960-c44bc252-932b-4b77-96a8-f9410bd666b0.PNG)

### Configure fw01
In order to have internet connectivity, the firewall needs to allow communications with (what will be) the web server--in this case it's the practice box. On fw01:
```
set firewall name WAN-to-DMZ rule 20 action accept
```
```
set firewall name WAN-to-DMZ rule 20 description "Allow WAN Access to practice HTTP"
```
```
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.6
```
```
set firewall name WAN-to-DMZ rule 20 destination port 80
```
```
set firewall name WAN-to-DMZ rule 20 protocol tcp
```
```
commit
```
```
save
```

Since firewall zones are currently set up, I opened up the firewalls so that I could update and download nginx on the DMZ network--this is short term and shouldn't stay that way. 

**WAN-to-DMZ are open temporarily** 

**DMZ-to-WAN are open temporarily** 
 
On practice (after the firewall has been configured):
```
sudo apt update
```
```
sudo apt install nginx
```
Now that nginx is installed on practice, it's important to create and customize the website:
 
Default page:
```
/var/www/index.html
```
Inside of this page, use HTML to set up a custom web page:
```
<html>
<title>
[USER]'s nginx webserver
</title>
<body>
Welcome to [USER]'s nginx webserver!
</body>
</html>
```
This will change how the homepage for the webserver looks!
 
Very helpful [resource](https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview) that covers this simple setup process.
 
In order to get connection from the webserver to mgmt01, we need to update the firewall:

```
set firewall name LAN-to-DMZ rule 25 action accept
```
```
set firewall name LAN-to-DMZ rule 25 description "Allow HTTP to mgmt01"
```
```
set firewall name LAN-to-DMZ rule 25 destination port 80
```
```
set firewall name LAN-to-DMZ rule 25 destination address 172.16.50.5
```
```
set firewall name LAN-to-DMZ rule 25 protocol tcp
```
```
set firewall name LAN-to-DMZ rule 25 source address 172.16.150.10
```
```
commit
```
```
save
```
Once this is set, you should be able to revert the firewalls back to their default drop state and ensure things still work as expected!
## Setting up a DHCP server on an Ubuntu box: 
**_Disclaimer: I did this as the last of the three skills practice, I recommend that you start with the Firewall backup, then the Nginx web server, then the password-less SSH, and finish with the DHCP setup due to resource limitations_** 

In order to set up a Ubuntu based DHCP server, we'll need to relocate an existing box (since the new box isn't available yet): 
 
In this case, I'll be "re-wiring" practice from the DMZ network over to the LAN network, where it can be used with wks01. 
 
Start by changing the network adapter in the VM settings, then go into the netplan config file and adjust the IP, netmask, and nameserver. Once that's all set, it should look like this: 
 
![screenshot04_10_23_2022](https://user-images.githubusercontent.com/71037439/197437733-13821fe1-a223-447c-b290-38d9a260c99f.PNG)
 
Don't forget to run `netplan try` and `netplan apply` after reconfiguring the netplan file. 
 
Another good step is to test for connectivity on the box, since we'll need to install DHCP. I pinged Google via hostname and IP to confirm that the connection was established. 
 
```
sudo apt install isc-dhcp-server
```
will install our DHCP service onto the box. 
 
The next step is to edit the DHCP configuration to meet the needs of our network:
```
vi /etc/dhcp/dhcpd.conf
``` 
We want to edit the subnet, netmask, range, gateway (or "routers" as it's called here), and nameservers (firewall IP). There's no domain name, so delete that line if it exists. I simply uncommented and edited the basic example, since it ensures that the formatting/spacing is correct. The end result should look something like this:
 
![screenshot07_10_23_2022](https://user-images.githubusercontent.com/71037439/197444524-3d88d532-3d3b-449b-b9fe-bde3f5ecb829.PNG)

Now that the configs have been updated, the service needs to be restarted in order to apply the changes:
```
sudo systemctl restart isc-dhcp-server.service
```
On the wks01 box, navigate into the network settings and change the settings so that the box is using DHCP! It should get assigned an IP address from the pool that was specified in the config file after restarting. It's a good idea to use `systemctl status isc-dhcp-server.service` after restarting, because you may need to troubleshoot based off of the logs available in `/var/log/syslog`.  

![screenshot06_10_23_2022](https://user-images.githubusercontent.com/71037439/197444322-543433de-6c9d-4c3a-ab07-f9b9352a300c.PNG) 

## Passwordless SSH from Windows to a Linux box 
Traveler is a Windows system, so it's important that we're familiar with setting up and implementing SSH password-less authentication to the jump box from a windows system. For this practice, we're going to use wks01 and mgmt01 for testing purposes (keep in mind that in the assessment, traveler will need to go through the firewall to get to the jump box on the LAN, and the firewall configuration will need to resemble what's currently set up for the communication between rw01 and jump).  

### Set up Windows machine & generate keypair
On the Windows machine, we need to download two different applications: PuTTY and PuTTYgen. PuTTYgen is used to generate the keypair, and PuTTY is used for the SSH to the Linux box. 
 
Go through the process of generating the key in PuTTYgen, and click "Save private key". 
 
Use PuTTY to SSH into mgmt01 (or the relevant Linux box) and sign in. When using PuTTY to SSH over to mgmt01 (or applicable Linux box, "right-clicking" inside of the file should paste the contents of your clipboard. This will allow you to insert the public key. Right now it's not too important where the key is, since it'll be moved to the new password less user shortly.
 
As the root user on the Ubuntu box, run the following to create a password-less user, create the directory, file, and set permissions:
```
adduser --disabled-password [PASSWORDLESSUSER]
```
```
mkdir /home/[PASSWORDLESSUSER]/.ssh
```
```
touch /home/[PASSWORDLESSUSER]/.ssh/authorized_keys
```
```
chown -R [PASSWORDLESSUSER]:[PASSWORDLESSUSER] /home/[PASSWORDLESSUSER]/.ssh
```
```
chmod 700 /home/[PASSWORDLESSUSER]/.ssh
```
```
chmod 600 /home/[PASSWORDLESSUSER]/.ssh/authorized_keys
```
Now that the user is set up and the public key is in the Linux box, navigate to the location of the public key in the Linux box, and copy the file contents over to the new "authorized_keys" file for the password-less user. This will append the key so as not to overwrite any existing information, if the user has any other keys being stored.
```
cat [PUBKEYFILENAME] >> /home/[PASSWORDLESSUSER]/.ssh/authorized_keys
```
`cat` the file path above and make sure the key made it over okay.
 
Now that the key has been moved and permissions have been set, the private key needs to be loaded in the desktop using Pageant. Locate where you saved the private key in your file system on the Windows box, and double-click the key. If you added a passphrase for access, you'll be prompted to enter it.  
 
On the Linux box, it's good to run the following to make sure that the service is set as expected:
```
echo "PubkeyAuthentication yes" >> /etc/ssh/sshd_config
```
```
systemctl restart sshd
```
 
Now the private key should be loaded onto the desktop and is theoretically ready for use. Use PuTTY and specify the address of the Linux server, and then input the password-less username. You should be brought right into the remote session!
# Problems and Troubleshooting 
The majority of the sticking points that I faced in this lab were related to the content that was provided from online resources-- there were a few configuration files that I didn't need to edit in order to get things working, even though the tutorial points to making edits in them. I used the syslog to understand where the system wasn't interpreting things well, and when I saw that the network interface wasn't pairing with the subnet declaration for DHCP, I tried undoing the edits to the additional config file that was mentioned in the tutorial, restarted the DHCP service, and that fixed the issue. Most of the commands for configuring the password-less SSH from Windows to Linux were similar, with the changes coming from using different tools and gestures.