# Lab Summary 
![image](https://user-images.githubusercontent.com/71037439/200351266-3d35114e-1728-42e6-a8cb-91e1e8bcb670.png)

# Useful Commands and Instructions 
## AD/DNS
### Configure mgmt02 to be a Windows Domain Controller (yourname.local)
Navigate to server manager on mgmt02. In server manager, select "Manage" in the taskbar, and then ensure you're using role-based or feature-based installation. Select mgmt02 as the server to install roles and features. On the next page, check the box next to "Active Directory Domain Services", and go through the installation process. Once this has completed, navigate to the flag in the taskbar, select it, and click the link titled "Promote this server to a domain controller". Since we're creating the domain, choose "Add a new forest" as the deployment operation. Remember that we're using yourname.local as the naming convention. Then, you'll be prompted to enter a Directory Services Restore Mode (DSRM) password--make sure to make note of this as it's critical for recovery should things go wrong. Keep the remaining settings at their default if this is the first domain controller being added to the network. The server should restart following installation, and you'll be prompted to login again.
### Configure forward and reverse dns records for all your hosts except for traveler and wks1

### Join wks1 to the domain

## CA
### Networking/configuring Rocky Linux

### Firewall configuration
You should only be able to access this system from mgmt01 using ssh, this will require host firewall changes on ca  and on fw-mgmt to include 
* host rich firewall rules that restrict by source address and destination port/protocol.
* a LAN-to-MGMT rule for CA management from mgmt01
## Linux CA
### Using easy-rsa package to create a Linux Certificate Authority
## Nginx
### Create a key and certificate signing request on nginx
### Transfer the csr from nginx to ca
### Sign the nginx certificate
### Return the signed certificate to nginx
### Configure nginx for ssl
### wks1: import ca.crt and make sure ca's public certificate is trusted as a Root Certificate Authority.
### Ensure that nginx's "Common name" matches the the name in DNS

# Problems and Troubleshooting 

# Tech Journal Questions 
