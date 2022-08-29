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

# Problems and Troubleshooting 

# Tech Journal Questions 