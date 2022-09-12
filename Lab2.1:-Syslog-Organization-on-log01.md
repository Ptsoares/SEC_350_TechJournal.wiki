# Lab Summary  
The goal of this lab is to set up a remote management console and configure some of the logging aspects of the network. 
# Useful Commands and Instructions
## Configuring **mgmt01**
Start by ensuring the network adapter is set to the LAN: The purpose of this machine is to copy and paste to your internal systems to include vyos
 
Sign in using the default credentials and give the new box an IP and provide the gateway and DNS server while setting up IPv4 network. (This should fall in the LAN IP range)

In order for the box to reach out to the internet, set up a NAT rule on **fw01** to point the LAN to the WAN:
```
configure
```
```
set nat source rule 15 description "NAT FROM LAN to WAN"
```
```
set nat source rule 15 outbound-interface eth0
```
```
set nat source rule 15 source address 172.16.150.0/24
```
```
set nat source rule 15 translation address masquerade
```
```
commit
```
```
save
```
Check to see that the rule has applied:
```
show nat source rule 15
```
### DNS Forwarding on fw01
```
set service dns forwarding listen-address 172.16.150.2
```
```
set service dns forwarding allow-from 172.16.150.0/24
```
```
set service dns forwarding system
```
```
commit
```
```
save
```
Restart network for testing purposes:
```
systemctl restart network
```
Test ping to check for internet access (on mgmt01):
```
ping 8.8.8.8
```
```
ping -c1 google.com
```
If properly configured, this should return packets successfully when pinging from mgmt01 out to the internet. 
## Add sudo user to mgmt01 
On mgmt01, make sure to add a sudo user and change the default password of any default accounts. Use `sudo -i` to elevate privileges and create a new user. You'll be prompted to enter and confirm a password immediately after adding the user.
 
Note that ubuntu uses different syntax for adding a sudo user than CentOS!!
```
usermod -aG sudo [username]
``` 
## Install Chrome Remote Desktop on mgmt01
Search for Google Chrome on your GUI-- it should already be installed. Launch Chrome and sign-in to your Google account. 
 
Go to the Chrome Web Store and find the remote desktop extension. "Add to Chrome". 
 
Install the Chrome remote desktop package in the terminal emulator:
```
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb -P /tmp
```
```
apt install /tmp/chrome-remote-desktop_current_amd64.deb
```
Once this is complete, navigate to the Chrome window and click on the extension. Select "Turn On", and enter a hostname (it should already be populated). Set a six digit PIN for accessing remotely. Click **Start**. The machine should populate itself! 
 
[Reference Source](https://www.helpwire.app/blog/chrome-remote-desktop-linux/#:~:text=Go%20to%20the%20Chrome%20web,to%20the%20search%20address%20bar.&text=Enable%20remote%20desktop%20connections%20by,extension%20and%20clicking%20Turn%20on.) 
 
Once Chrome Remote Desktop is set up, **make sure to sign out of your account in the VM and close the window** before attempting to remote in from outside of vcenter. This is a re-occurring issue with Linux boxes, it doesn't happen to Windows boxes. If you start the extension outside of vcenter, click on the new box, and enter your PIN, it should be possible to access the box remotely! 
 
## Log organization on log01 (Storing logs in a directory hierarchy)
**Before editing the rsyslog file make sure you're root or have sudo privileges to edit the file**
Navigate to `/etc/rsyslog.conf` and re-comment the four variables (for TCP and UDP syslog reception), it should look like this:
```
# Provides UDP syslog reception
#$ModLoad imudp
#$UDPServerRun 514

# Provides TCP syslog reception
#$ModLoad imtcp
#$InputTCPServerRun 514
```  
When in vim, make sure to write and quit (`:wq`) out of the file editor after using `i` to enter insert mode and comment out the necessary lines. 
 
This process occurred so that a new configuration file can be used, thus undoing previous config actions is necessary. 
 
### Custom rsyslog drop in file 
Change into the proper directory: 
```
cd /etc/rsyslog.d
``` 
Use `wget` to access a GitHub file that contains the config file contents.
```
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
``` 
`cat` the file to confirm the content is correct.
```
cat 03-sec350.conf
``` 
### Restart rsyslog and test
```
systemctl restart rsyslog
```
Once this has completed, go onto the webserver (web01) and run:
```
logger -t test Testing from web01- custom rsyslog configuration
```
Then, back on the log server (log01), enter the following. There should be a result now that we've generated a log in the test file:
```
ls -lR --color /var/log/remote-syslog/
``` 
If the result is there, `cat` the log file and use tab completion to fill out the file path:
```
cat /var/log/remote-syslog/[WEBSERVER HOSTNAME]/2022.09.11.SEC350.log
```
_note that "2022.09.11" should be replaced with the applicable date_ 
 
This should return the message written on web01, demonstrating that the logging system is working. 
## web01: Logging Authorization Events 
The next task is to modify the rsyslog client config on the web server so authentication events are forwarded to the log server. 
 
Navigate to `/etc/rsyslog.d/sec350.conf` on web01, and edit the file to reflect the following:
```
user notice @172.16.50.5
authpriv.* @172.16.50.5
``` 
Restart the rsyslog servive on web01:
```
systemctl restart rsyslog
``` 
In order to verify that this configuration change is working as expected, complete the next subsection.
### mgmt01->ssh->web01 
The goal of this section is to ssh into web01 from mgmt01, and intentionally enter the wrong password in order to generate a login error in the logging system. 
```
ssh [USERNAME]@172.16.50.3
```
Make sure you enter the wrong password once or twice first. 
 
From mgmt01, ssh into log01 and locate the sshd log file, it should be somewhere similar to:
```
/var/log/remote-syslog/web01/2022.09.11.sshd.log
```
When someone `cat`s the file, it should show a "failed password for [USERNAME]" message in the log. 
## fw01: Logging Authorization Events
The purpose of this section is to adjust the vyos configuration and have it send authentication messages from fw01 to log01. Eventually the excess authentication messages will be filtered out. 
 
### How to change the default password in vyOS  
[Reference](https://support.vyos.io/en/kb/articles/set-change-the-password-of-a-user)
```
configure
```
```
set system login user [USERNAME] authentication plaintext-password [PASSWORD]
```
```
commit
```
```
save
```
### Adjust the vyos configuration to send authentication messages from fw01 to log01
```
configure
```
```
set system syslog host 172.16.50.5 facility authpriv level info
```
```
commit
```
```
save
``` 
Exit out until you are prompted to login again in vyOS. When logging in, fw01 should send an event log to log01. As with the mgmt01 situation, make sure to make an error when logging in to confirm that the logging system is picking up on this. 
### Check logs on log01
Install the tree package:
```
yum install tree
```
Show a directory tree of the remote-syslog, and then present the failed logon attempts from fw01:
```
tree /var/log/remote-syslog/
```
```
cat [SERVERNAME]/2022.09.11.sshd.log
```
# Problems and Troubleshooting 
Most of the issues that I encountered while performing this lab had to do with typos-- it's very important to double or even triple-check your config files, in case you mistyped a word or hit the wrong key. 
 
**Note that passwords with a "$" symbol can prevent access to the firewall, don't advise using them unless escape characters are used**