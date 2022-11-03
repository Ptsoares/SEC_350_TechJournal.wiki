# Lab Summary 
The goal of this lab is to configure a Wireguard VPN tunnel for a remote administrator.
![image](https://user-images.githubusercontent.com/71037439/199038241-cdf87da5-9382-48fb-950f-53ffb8d98e8e.png)
# Useful Commands and Instructions 
## Install the Windows Wireguard Client on traveler
Navigate to https://www.wireguard.com/install/ and select the Windows installer. 
 
After running through the installer, create a new VPN tunnel with the name of the destination box (in this case mgmt-vpn). To do this, hit the drop-down arrow next to "Add Tunnel" and select the empty tunnel option. Make sure to copy the public key! 
## Configure wg0 on edge01
Now we need to configure a Wireguard interface on the firewall. Return to edge01 (keep in mind that these need to all be run before committing, otherwise you'll be thrown an error):
```
configure
```
```
run generate pki wireguard key-pair install interface wg0
```
```
set interfaces wireguard wg0 address '10.0.99.1/24'
```
```
set interfaces wireguard wg0 peer [PEER-HOSTNAME] allowed-ips '10.0.99.100/32'
```
```
set interfaces wireguard wg0 peer [PEER-HOSTNAME] public-key "[PEER-PUBKEY]"
```
```
set interfaces wireguard wg0 port '51820'
```
```
commit
```
```
save
``` 
Keep the public key that edge01 generated on hand! You'll need it for the next section and as of right now I'm not sure of a location to retrieve it. 
## Complete the Wireguard configuration on traveler
Return to the traveler box, where Wireguard is being set up: 
  
Right click on the desired tunnel, and select Edit. Make sure you've selected the tunnel we made earlier.  
 
Add an address under the PrivateKey, which should be set to the host address for the wg0 network that we just established. 
 
Add a section titled [Peer]. 
 
Copy the public key generated on edge01 over to traveler and insert under the peer header. 
 
Set the allowed IPs to represent the wg network and the mgmt network. Finally, set the endpoint to the WAN IP of edge01. See the screenshot below for reference:
![image](https://user-images.githubusercontent.com/71037439/199047547-451ab035-be43-4947-a20b-eda88375a546.png)
## Firewalls
Two more network firewalls need to be created now that there's a new interface. 
### VPN-TO-LAN
```
configure
```
```
set firewall name VPN-to-LAN default-action drop
```
```
set firewall name VPN-to-LAN rule 1 action accept
```
```
set firewall name VPN-to-LAN rule 1 state established enable
```
```
set firewall name VPN-to-LAN rule 10 description "Allow Traveler-->mgmt02 via tcp/3389"
```
```
set firewall name VPN-to-LAN rule 10 action accept
```
```
set firewall name VPN-to-LAN rule 10 source address 10.0.99.100
```
```
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
```
```
set firewall name VPN-to-LAN rule 10 protocol tcp
```
```
set firewall name VPN-to-LAN rule 10 destination port 3389
```
```
commit
```
```
save
```
### LAN-TO-VPN
```
configure
```
```
set firewall name LAN-to-VPN default-action drop
```
```
set firewall name LAN-to-VPN rule 1 action accept
```
```
set firewall name LAN-to-VPN rule 1 state established enable
```
```
commit
```
```
save
```
### VPN Zone
We need to create a new zone policy for the wg0 interface and relate it to the LAN:
```
configure
```
```
set zone-policy zone VPN interface wg0
```
```
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
```
```
commit
```
```
save
```
### LAN Zone
Now that the LAN interface is related, we need to establish a relation in the other direction:
```
configure
```
```
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
```
```
commit
```
```
save
```
### LAN-TO-MGMT
```
set firewall name LAN-to-MGMT rule 30 action accept 
```
```
set firewall name LAN-to-MGMT rule 30 description "Allow Traveler->mgmt02 via tcp/3389"
```
```
set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
```
```
set firewall name LAN-to-MGMT rule 30 destination port 3389
```
```
set firewall name LAN-to-MGMT rule 30 protocol tcp
```
```
set firewall name LAN-to-MGMT rule 30 source address 10.0.99.100
```
```
commit
```
```
save
```
## RDP
In order to configure RDP between Traveler and mgmt02, we need to adjust the settings on the management box after the firewall is configured. This is achieved by navigating to the "Control Panel", then "System and Security", and "Allow remote access". The easiest way to do this for the named administrative user is to be logged in as the named admin user when working on this process. Once you've opened the "System Properties" window, select "Allow remote connections to this computer" and when you click "Select Users..." you should see a message that states "[ADMINUSER] already has access." If this is the case, select "OK" then "Apply" and then "OK" again to apply your changes. It should now be possible to run remote desktop from Traveler, log in as the named admin user, and access mgmt02 from the edge of the network.
## Firewall Configs
### edge01
[Week 10 config](https://github.com/Ptsoares/SEC_350_TechJournal/blob/main/edge01-config.week10.txt)
### fw-mgmt
[Week 10 config (mgmt)](https://github.com/Ptsoares/SEC_350_TechJournal/blob/main/fw-mgmt.config.week10.txt)
