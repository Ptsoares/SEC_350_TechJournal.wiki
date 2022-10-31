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

# Problems and Troubleshooting 

# Tech Journal Questions 