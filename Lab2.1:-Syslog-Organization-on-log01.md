# Lab Summary 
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
 
Once Chrome Remote Desktop is set up, **make sure to sign out of your account in the VM and close the window** before attempting to remote in from outside of vcenter. This is a reoccurring issue with Linux boxes, it doesn't happen to Windows boxes. If you start the extension outside of vcenter, click on the new box, and enter your PIN, it should be possible to access the box remotely!
# Useful Commands and Instructions 

# Problems and Troubleshooting 

# Tech Journal Questions 