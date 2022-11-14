# Lab Summary 
![image](https://user-images.githubusercontent.com/71037439/200351266-3d35114e-1728-42e6-a8cb-91e1e8bcb670.png)
# Useful Commands and Instructions 
## AD/DNS
### Configure mgmt02 to be a Windows Domain Controller (yourname.local)
Navigate to server manager on mgmt02. In server manager, select "Manage" in the taskbar, and then ensure you're using role-based or feature-based installation. Select mgmt02 as the server to install roles and features. On the next page, check the box next to "Active Directory Domain Services", and go through the installation process. Once this has completed, navigate to the flag in the taskbar, select it, and click the link titled "Promote this server to a domain controller". Since we're creating the domain, choose "Add a new forest" as the deployment operation. Remember that we're using yourname.local as the naming convention. Then, you'll be prompted to enter a Directory Services Restore Mode (DSRM) password--make sure to make note of this as it's critical for recovery should things go wrong. Keep the remaining settings at their default if this is the first domain controller being added to the network. The server should restart following installation, and you'll be prompted to login again.
### Configure forward and reverse dns records for all your hosts except for traveler and wks1
Open server manager on mgmt02, select DNS from the sidebar, right-click the server, and open DNS Manager. From here, we're going to add A and PTR records for each of the hosts on the network, with the exception of traveler and wks01. Start by navigating to the yourname.local folder under the Forward Lookup Zones folder, and select "New Host (A or AAAA)..." which will open a window that requests the hostname, IP address, PTR records, etc. When adding the firewalls, make sure to specify the LAN address for edge01, and the MGMT address for fw-mgmt. After you've added all the relevant A records, navigate to the "Reverse Lookup Zones" folder, right-click, and add a new zone. You'll use all of the defaults, and input each of the network addresses as different zones (DMZ, LAN, and MGMT). Once these have been added, return to the Forward Lookup Zones folder, and double-click on each A record, and make sure the "Add associated PTR record" option is unselected and then re-selected, and hit "Apply" then "OK". This will add PTR records for each of the hosts. Refresh the DNS Manager and check the "Reverse Lookup Zones" folder to ensure the PTR records were added.
### Join wks1 to the domain
In order to add wks01 to the domain, there needs to be a new firewall rule on fw-mgmt. This will require an initially permissive set of LAN-to-MGMT rules such that the 172.16.150.0/24 subnet can initiate connections to the DC. Once you've navigated to the fw-mgmt box, use the following to open up a connection between the LAN and the DC:
```
configure
```
```
set firewall name LAN-to-MGMT rule 35 action accept
```
```
set firewall name LAN-to-MGMT rule 35 description "Allow LAN addresses -> DC"
```
```
set firewall name LAN-to-MGMT rule 35 destination address 172.16.200.11
```
```
set firewall name LAN-to-MGMT rule 35 source address 172.16.150.0/24
```
```
commit
```
```
save
```
Now that the firewall rule has been added to allow connections between the LAN network and the DC, we can add the wks01 box to the domain. Navigate to wks01, open the control panel, adjust the network settings to point to the new DNS, and point to mgmt02 IP. Once you've added/applied the new setting, return to the control panel -> System and Security -> System -> Change settings ->  Change -> Member of "Domain", and specify yourname.local. 
## CA
### Networking/configuring Rocky Linux
Set the network adapter to the MGMT network, and logon with default credentials. Use `nmtui` to configure the network settings. Set DNS to the new DC, make sure to change the hostname to ca-yourname, and reboot to apply changes. Now, reset the default password for root, and add a named admin user account. Once this is taken care of, make sure to add the new A and associated PTR record in DNS manager on the DC.
### Firewall configuration
You should only be able to access this system from mgmt01 using ssh, this will require host firewall changes on ca  and on fw-mgmt to include 
* Host rich firewall rules that restrict by source address and destination port/protocol.
* A LAN-to-MGMT rule for CA management from mgmt01 
 
Let's start with the local firewall commands--from the ca box, we need to use firewalld to set some firewall rules to only allow SSH from mgmt01:
```
firewall-cmd --add-rich-rule='rule family=ipv4 source address=172.16.150.10/24 service name=ssh log prefix="SSH Logs" level="notice" accept' --permanent
```
```
firewall-cmd --reload
```
Test to see that the system is still running properly with:
```
systemctl status firewalld
```
Make sure to enable the firewall service too:
```
systemctl enable firewalld
```
The next step in setting up the firewalls is to configure the network firewall on fw-mgmt (LAN-to-MGMT) again to allow CA management from mgmt01.
```
set firewall name LAN-to-MGMT rule 40 action accept
```
```
set firewall name LAN-to-MGMT rule 40 description "Allow MGMT01->SSH->CA"
```
```
set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.12
```
```
set firewall name LAN-to-MGMT rule 40 source address 172.16.150.10
```
```
set firewall name LAN-to-MGMT rule 40 destination port 22
```
```
set firewall name LAN-to-MGMT rule 40 protocol tcp
```
```
commit
```
```
save
```
## Linux CA
The CA box isn't currently set up to allow access to the internet (can ping the internal network however). In  order to change this, the firewall needs to be temporarily opened so that packages can be installed on the box--sadly there are no other Rocky or Cent distros available on the network we can SCP packages from directly to divert this issue.  
 
The easiest way to do this at the moment is to... Change the network adapter :( 
 
I changed the CA box to the LAN network adapter, quickly set the IP to a LAN address + the default gateway, then I installed the following:
```
sudo yum install epel-release
```
```
sudo yum install easy-rsa
```
Once these were all set, I returned the network adapter to the MGMT network, and reset the network settings I'd adjusted in nmtui.
### Using easy-rsa package to create a Linux Certificate Authority
As the named sudo user on the CA box run the following:

Create the new directory **without sudo**:
```
mkdir ~/easy-rsa
```
Create a symlink to point from the directory we just created to the package files that were installed earlier:
```
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/
```
Restrict access to the PKI directory:
```
chmod 700 /home/[USER]/easy-rsa
```
Initialize the PKI inside the directory:
```
cd ~/easy-rsa
```
```
./easy-rsa init-pki
```
This should respond with a message that the initialization is complete, and now a CA can be created. It'll also specify the directory location. 
 
Now, create a file called "vars" in the easy-rsa directory, and fill it out to resemble the following:
```
set_var EASYRSA_REQ_COUNTRY   "US"
set_var EASYRSA_REQ_PROVINCE  "Vermont"
set_var EASYRSA_REQ_CITY      "Burlington"
set_var EASYRSA_REQ_ORG       "Champlain College"
set_var EASYRSA_REQ_EMAIL     "admin@sec350.net"
set_var EASYRSA_REQ_OU        "SEC350"
set_var EASYRSA_ALGO          "ec"
set_var EASYRSA_DIGEST        "sha512"
```
Once you've finished writing the config file, run the following. You'll be prompted to enter a passphrase, keep track of this:
```
./easyrsa build-ca
```
You'll also be prompted to enter a common name--make sure this reflects the DNS name for the box.
 
Also note that the ca.crt file and ca.key file can be located in `~/easy-rsa/pki/ca.crt` and `~/easy-rsa/pki/private/ca.key`, respectively.
## Nginx
### Create a key and certificate signing request on nginx
```
openssl req -new -newkey rsa:2048 -nodes -keyout [SERVERNAME].key -out [SERVERNAME].csr
```
after running this command you'll need to answer some questions, namely the ones that were filled out earlier while creating the "vars" file on the CA box. You'll also have the option of entering a password and a company name. I entered a password, and skipped the company name. Again, remember to use the DNS name for the common name entry! 
### Transfer the csr from nginx to ca, sign the nginx certificate
Assuming you're ssh'd into the nginx box from mgmt01, you can `cat` the .csr file and copy/paste it into the other ssh session running on mgmt01 that's connected to the CA box. I created a file in the `tmp` directory titled "[SERVERNAME]-server.req" and pasted the .csr there. Once this has happened, the file can be signed:
```
cd ~/easy-rsa
```
```
./easyrsa import-req /tmp/[FILENAME].req [SERVERNAME]
```
This should have an output that the request has been successfully imported and the name can be used for signing operations.
```
./easyrsa sign-req server [SERVERNAME]
```
The filepath of the signed .crt should be specified in the file output (note that you need to accept the creation and enter in the password if applicable). In this case, the filepath to locate the newly generated signed certificate is: 

`/home/[NAMEDSUDOUSER]/easy-rsa/pki/issued/[SERVERNAME].crt` 
 
This file needs to be returned to the nginx server now that it's been signed.
### Return the signed certificate to nginx
The CA certificate (the one that we created much earlier, not the one we just made above) still needs to be copied onto the nginx server, so we're going to start with that. While ssh'd onto both the CA box and the nginx server, navigate to `/usr/local/share/ca-certificates/` on nginx, create a file called "ca.crt" and paste the contents of the ca.crt file from the CA box into this file. Write the file, and then import the certificate with:
```
sudo update-ca-certificates
```
This will allow the nginx server to trust the certificates that have been signed by the CA. 
 
_**PENDING DELETION START**_
 
~~Now that this has been completed, we can move onto importing the signed nginx certificate. The private key that was generated for nginx must be copied to the `/etc/ssl/private` directory. Navigate to the location of the private key (in my case the sudouser's home directory):~~
```
cp nginx.key /etc/ssl/private/nginx.key
```
~~This will copy over the private key to the new directory--step one of utilizing the signed certificate. Now, we need to move the signed certificate into the `/etc/ssl/certs` directory just like the "ca.crt".~~
 
~~Next, open the configuration file for nginx, where the server is going to point to the certificates:~~

```
vi /etc/nginx/sites-available/default
```
~~Uncomment the two listen lines under "SSL configuration". Underneath these two lines, add the following:~~
```
ssl_certificate /etc/ssl/certs/nginx01-parker.crt;

ssl_certificate_key /etc/ssl/private/nginx.key;
```
~~Write and quit out of the file, and then restart nginx:~~
```
systemctl restart nginx
```
_**PENDING DELETION END**_
### Configure nginx for ssl
Check to see if openssl is installed on nginx:
```
apt install openssl
```
You'll be notified if it already exists. Now, make the `ssl` directory:
```
mkdir /etc/nginx/ssl
```
Copy the signed certificate and the server key to the directory.
 
Now we need to edit the nginx configuration file:
```
cd /etc/nginx/sites-available
```
```
vi default
``` 
Here's the edits to the config file currently: 

![Screenshot 2022-11-13 223300](https://user-images.githubusercontent.com/71037439/201569557-46f57514-2cd8-4679-8d6b-07f1dc1690dc.png)
 
Note that the server block on top is the default setup with port 80 initialized, and I added the redirect to HTTPS from HTTP. The second server block shown was added onto the default. 
### firewall configuration (allow 443)
LAN-to-DMZ will not allow port 443 traffic as currently configured--we need to add a rule to allow ssl traffic:
```
set firewall name LAN-to-DMZ rule 20 action accept
```
```
set firewall name LAN-to-DMZ rule 20 description "Allow wks01 -> 443/tcp -> nginx"
```
```
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.5
```
```
set firewall name LAN-to-DMZ rule 20 destination port 443
```
```
set firewall name LAN-to-DMZ rule 20 protocol tcp
```
If you wanted to access the webserver from Traveler, the NAT destination address would need to be change to reflect the new port as well (out of scope for this lab).
### wks1: import ca.crt and make sure ca's public certificate is trusted as a Root Certificate Authority. `cat` "ca.crt" in the CA's remote session, and copy the entire file.
For this step I copied the ca.crt file to clipboard and pasted the contents into notepad, saving the file under the original name, and placing it on the desktop for ease of access. Once this was completed, I double-clicked the certificate, then selected "Install Certificate..."-> Local Machine -> "Yes" -> "Place all certificates in the following store" -> "Browse" -> "Trusted Root Certification Authorities" -> "OK" -> "Next" -> "Finish" -> "OK".
# Problems and Troubleshooting 
I was having trouble joining wks01 to the domain, and the issue was that the firewall rule on fw-mgmt needed to open up more in terms of protocols. In this case, removing the protocol specification when setting up the firewall rule helped.
Despite figuring out all of the firewall commands, setting up the root certificate on the Windows workstation, and generating all of the certificate authority files, I was still having trouble with accessing the web server from wks01. Ultimately, I had been focusing heavily on the nginx config when in fact I needed to be lower in the OSI model, and getting the firewall configured to allow port 443 traffic through the LAN-to-DMZ network firewall. Once I did this, my issue went away, since my firewall was blocking HTTPS traffic.