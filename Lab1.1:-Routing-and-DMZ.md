# Lab Summary 
The goal of this lab is to route the VM network for this course and begin establishing a DMZ
# Useful Commands and Instructions 
## xubuntu routing 
Confirm that the network adapter is set to the correctly
### Change password of default user and added new sudouser to xubuntu machine: 
 
`passwd` 

`sudo adduser [user]` 

`sudo usermod -aG sudo [user]`
 
### Set hostname: 

`sudo hostnamectl set-hostname [hostname]` 
 
### Set static IP on xubuntu machine: 
Within the GUI, locate the taskbar. Select the ethernet icon and the first wired connection. Select the IPv4 tab, click "add" and enter the IP address, subnet mask, and gateway. Below, add the DNS server address, and click "save".

## Routing vyos:
### Assign network adapters
Vital: The first network adapter should be set to the WAN, the second network adapter should be set to the DMZ, and the third (a new network adapter that has to be added) is set to the LAN. 
 
login to the system with appropriate credentials and then set the hostname:
 
`configure` 
 
`set system host-name fw01-[yourname]`
 
`commit` 
 
`save` 
 
`exit` 
 
The `configure`, `commit`, `save` and `exit` commands are crucial for applying any changes and ensuring that they persist. 
 
You can use `show interfaces` while in `configure` mode or not, with a more detailed interface description while under the former state.  
 
### Deleting interfaces: 
As long as you're within `configure` first, running  
 
`delete interfaces ethernet [interface name, ex. eth0] address [address type, ex. dhcp]`  
 
followed by `commit` and `save` will delete an interface. 
 
### Setting an interface w/ a description 
`configure` 
 
`set interfaces ethernet [interface] description [description]` 
 
`commit` 
 
`save` 
 
`exit` 
 
### Setting an interface w/ an address
`configure` 
 
`set interfaces ethernet [interface] address [ipaddress]/[mask]` 
 
`commit` 
 
`save` 
 
`exit`
 
### vyos troubleshooting 
Note that adding an address will simply append the address to the existing list and not overwrite an existing address. You will need to manually delete existing addresses. If there are any errors in the entry (ex. an interface description was added to an interface that doesn't exist), you'll need to discard the bad commit in order to save other changes. 
 
### Configuring gateway and DNS 
*NEED TO RE-WRITE ☹️*
## Configuring httpd on web01
Update packages:
```
yum -y update
```
Install Apache:
```
yum install httpd
```
Start and enable automatic start on boot:
```
systemctl start httpd
```
```
systemctl enable httpd
```
Confirm the status of Apache:
```
systemctl status httpd
```
## Configuring firewall on web01
Allow HTTP and HTTPS traffic permanently (since CentOS 7 blocks Apache by default):
```
firewall-cmd --zone=public --permanent --add-service=http
```
```
firewall-cmd --zone=public --permanent --add-service=https
```
Reload the firewall to apply changes:
```
firewall-cmd --reload
```
```
firewall-cmd --list-all
```
The command above will list allowed/active services. 
## Testing httpd on web01 from rw01 
### Adding a static route
Adding a static route will tell any address in the DMZ to route via the firewall's WAN interface: Anything in 172.16.50.0/29 will pass through the 10.0.17.XXX router 
 
To do this, go to rw01: 
 
Select the network settings, then the IPv4 tab, and click the button called "routes". Click "Add" and type in the network address (172.16.50.0 in this case). Add the netmask (255.255.255.248 is the netmask for /29), and include the WAN gateway (in this example it was 10.0.17.XXX). Then select "OK" and make sure to restart the network in order to apply changes. 
 
## Configuring rsyslog on log01
### Firewall
Use `firewall-cmd` to allow UDP 514 and TCP 514 permanently:
```
firewall-cmd --zone=public --permanent --add-port=514/tcp
```
```
firewall-cmd --zone=public --permanent --add-port=514/udp
```
```
firewall-cmd --reload
```
Check to ensure the ports are open:
```
firewall-cmd --list-all
```
### Modify the `/etc/rsyslog.conf` file:
Change the file formatting to reflect the following (uncomment the variables below):
```
# Provides UDP syslog reception
$ModLoad imudp
$UDPServerRun 514

# Provides TCP syslog reception
$ModLoad imtcp
$InputTCPServerRun 514
```
Restart rsyslog to apply changes:
```
systemctl restart rsyslog
```
Look for evidence that rsyslog is listening to the appropriate ports:
```
netstat -tupan | grep 514
```
## Configuring rsyslog client on web01
cd into the rsyslog directory:
```
cd /etc/rsyslog.d
```
Create the file:
```
vi sec350.conf
```
Within the file, input:
```
user.notice @[IP of syslog server]
```
### Test rsyslog messaging from web01 to log01
Use log01 to monitor:
```
sudo tail -f /var/log/messages
```
Change over to web01 and use the logger to send a syslog message:
```
logger -t test TESTFROMWEB01TOLOG01
```
Back on log01 you should see the message populated at the bottom of the log.
# Problems and Troubleshooting 
I was having trouble establishing an internet connection on my boxes that were part of the DMZ. Looking back on the earlier parts of the lab, I realized that the subnet was set incorrectly (it was set to /24 not /29) on vyOS even though it was correct on the other VMs. Ultimately this provided me with internet connectivity, but didn't resolve the hostname resolution issue. After looking through `nmtui` I'd forgotten to change the IPv4 designation from "Automatic" to "Manual". Once again big problems occurred due to minor mistakes!
# Tech Journal Questions 
* Include a VYOS journal entry
* Include a syslog journal entry