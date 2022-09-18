# Lab Summary 
The goal of this lab is to segment the existing network (adding a firewall) and add another network--once this is complete, log01 will be relocated so that it's more protected.
# Useful Commands and Instructions 
## Configuring wks01
Before powering on the VM, remember to set the network adapter to the LAN. Once the workstation is powered on, sign in with default credentials, and the first priority is to change the hostname, then network the box:
### Networking wks01
Settings -> System -> About -> "Rename this PC" -> ENTER HOSTNAME -> "Next" -> "Restart later" 
 
Settings -> Network & Internet -> Ethernet -> Change adapter options -> Ethernet0 -> Properties -> Internet Protocol Version 4 (TCP/IPv4) -> "Use the following IP address:" -> ENTER IP, ENTER SUBNET, ENTER GATEWAY, ENTER DNS -> "OK" -> "OK" -> "Close" -> WINDOWS ICON -> Power -> Restart 
### Adding a named user to wks01
Open a command prompt as administrator and add a new user: 
```
net user [USERNAME] [PASSWORD] /add
```
`net user` will confirm account creation. 
 
Add the user to the admin group:
```
net localgroup administrators [USERNAME] /add
```
## setting up fw-mgmt
The management firewall will further segment the network, protecting the administrator systems from the main LAN. 
 
Start by setting the network adapters 1 and 2 to the **LAN and MGMT networks, respectively**. 
 
Login with default credentials, change the default password, and set descriptions for each interface as well as adding the interface addresses (Notes on this can be found in the first VyOS configuration earlier in this course, but use the following addresses):
```
Interface    IP Address      Description
---------    ----------      -----------
eth0         172.16.150.3/24 SEC350-LAN
eth1         172.16.200.2/28 SEC350-MGMT
lo           127.0.0.1/8
``` 
Also note that the gateway next-hop should be set to fw01's LAN interface address, and dns forwarding needs to also be set appropriately so that traffic is allowed from the mgmt subnet and interface. 
### Step-by-step on VyOS
### Assign network adapters
Vital: The first network adapter should be set to the LAN and the second network adapter should be set to the MGMT. 
 
Login to the system with appropriate credentials and then set the hostname:
```
configure
``` 
```
set system host-name fw-mgmt-[YOUR_NAME]
```
```
commit
``` 
```
save
``` 
```
exit
``` 
  
You can use `show interfaces` while in `configure` mode or not, with a more detailed interface description while under the former state.  
 
### Deleting interfaces: 
As long as you're within `configure` first, running  
 
```
delete interfaces ethernet [INTERFACE_NAME, ex. eth0] address [ADDRESS_TYPE, ex. dhcp]
```  
 
followed by `commit` and `save` will delete an interface. Make sure to delete any DHCP interfaces.
 
### Setting an interface w/ a description 
```
configure
```  
```
set interfaces ethernet [INTERFACE] description [DESCRIPTION]
``` 
```
commit
``` 
```
save
``` 
```
exit
``` 
### Setting an interface w/ an address
```
configure
``` 
```
set interfaces ethernet [INTERFACE] address [IP_ADDRESS]/[MASK]
``` 
```
commit
``` 
```
save
``` 
```
exit
```
### vyos troubleshooting 
Note that adding an address will simply append the address to the existing list and not overwrite an existing address. You will need to manually delete existing addresses. If there are any errors in the entry (ex. an interface description was added to an interface that doesn't exist), you'll need to discard the bad commit in order to save other changes. 
 
### Configuring gateway and DNS 
The default gateway and DNS server for the firewall (fw-mgmt) needs to be set in order to connect out to the internet:
```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
```
```
set system name-server 172.16.150.2
```
```
commit
```
```
save
```
Rebooting the servers can ensure that changes are applied prior to testing internet connectivity
### Configuring fw-mgmt for NAT and DNS Forwarding on fw-mgmt
```
configure
```
```
set nat source rule 20 description "NAT FROM MGMT to LAN"
```
```
set nat source rule 20 outbound-interface eth0
```
```
set nat source rule 20 source address 172.16.200.0/28
```
```
set nat source rule 20 translation address masquerade
```
```
commit
```
```
save
```
Check to see that the rule has applied: 
``` 
show nat source rule 20
```
### DNS Forwarding on fw-mgmt
Tell fw-mgmt to forward DNS requests from the MGMT interface:
```
set service dns forwarding listen-address 172.16.200.2
```
```
set service dns forwarding allow-from 172.16.200.0/28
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
Use `reboot` after exiting out of the configuration mode to restart the network and check to see that changes were applied-- it should be possible to ping out to google via both IP and hostname:
```
ping 8.8.8.8
```
```
ping -c1 google.com
```
# Problems and Troubleshooting 

# Tech Journal Questions 