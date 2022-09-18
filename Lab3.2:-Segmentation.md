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
 
Login with default credentials, change the default password, and set descriptions for each interface as well as adding the interface addresses (Notes on this can be found in the first VyOS configuration earlier in this course, but use the following addresses, and don't set up NAT):
```
Interface    IP Address      Description
---------    ----------      -----------
eth0         172.16.150.3/24 SEC350-LAN
eth1         172.16.200.2/28 SEC350-MGMT
lo           127.0.0.1/8
``` 
Also note that the gateway next-hop should be set to fw01's LAN interface address, and dns forwarding needs to also be set appropriately so that traffic is allowed from the mgmt subnet and interface. 
## Step-by-step on VyOS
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
Use `reboot` after exiting out of the configuration mode to restart the network. 
## Configuring mgmt02
Start by assigning mgmt02 to the MGMT network adapter. 
 
Change the hostname, add an administrative user, and then network the box (refer to the instructions for wks01 earlier). In this case, use the following network information:
 
**IP Address:  172.16.200.11** 

**Netmask:  255.255.255.240** 

**Gateway:  172.16.200.2** 

**DNS:  172.16.200.2** 

## RIP on fw01 and fw-mgmt
Using RIP routing, it will allow fw01 and fw-mgmt to know of each other's networks. 
 
Starting with **fw01**, enable RIP on the LAN and advertise the DMZ:
```
set protocols rip interface eth2
```
```
set protocols rip network 172.16.50.0/29
```
Now, on **fw-mgmt**, enable RIP on the LAN and advertise MGMT:
```
set protocols rip interface eth0
```
```
set protocols rip network 172.16.200.0/28
```
The next step is to set up NAT from MGMT to WAN on **fw01**:
```
configure
```
```
set nat source rule 20 description "NAT FROM MGMT to WAN"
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
```
exit
```
## Moving log01 (again)
Now it's time to move log01 onto the MGMT network and off of the LAN. This is going to break a lot of things, and it's important to consider all of the places where a log01 IP address has been used in configuration. 
 
Change the network adapter for log01 from LAN to MGMT. Use `nmtui` to edit the IP, gateway and DNS address of log01 so that it resides in the MGMT network. Reboot the machine or deactivate and reactivate the interface.

Starting points: fw01 and web01 have syslog configs that point to an old log01 IP, therefore those need to be updated. Wazuh cannot run correctly until the ossec.conf file is modified (the server address needs to be changed to reflect the new IP). 
### Updating web01
Navigate to the ossec.conf file as root user and modify the server address. Restart the wazuh-agent service.
```
vi /var/ossec/etc/ossec.conf
```
Locate the server address, and update it. 
```
systemctl restart wazuh-agent
```
Navigate to the drop-in file and update the IP address:
```
vi /etc/rsyslog.d/sec350.conf
```
Change the IP on both lines and `:wq` out of it once finished.
### updating fw01 
syslog settings need to be updated so that fw01 sends logs to the correct IP:
```
configure
```
```
delete system syslog host 172.16.150.5
```
```
commit
```
```
save
```
```
set system syslog host 172.16.200.10 facility authpriv level info
```
```
commit
```
```
save
``` 
## Logging
Reconfigure web01 to send logs to wazuh on log01's new IP.
This should've already been completed earlier in the lab, so long as the relevant pointers to the new log01 IP was updated.
### Testing
It's a good idea to test your systems and ensure that everything is running as intended.
 
Use logger to check if log01 is receiving logs from web01:
```
logger -t test "This is a test message to log01 on the management network"
``` 
On log01, you should be able to locate this test log from the logger with:
```
tail *.test.log
```
This is achieved by navigating to `/var/log/remote-syslog/web01-[YOUR_NAME]` as root user.

# Problems and Troubleshooting 
I accidentally set up NAT for fw-mgmt in the lab incorrectly, so I had to use `del nat source rule 20` in order to delete the configuration so that RIP could be used instead. 
 
When looking to output the relevant commands for firewall configuration in a VyOS box, make sure to exit out of configure mode prior to running the following command:
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
``` 
See the code for firewall configuration up to week 3 in the code section under the titles "[fw-mgmt.config.week3.txt](https://github.com/Ptsoares/SEC_350_TechJournal/blob/main/fw-mgmt.config.week3.txt)" and "[fw01.config.week3.txt](https://github.com/Ptsoares/SEC_350_TechJournal/blob/main/fw01.config.week3.txt)"