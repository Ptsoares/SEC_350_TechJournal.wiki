# Lab Summary 
The goal of this lab is to mask the presence of the DMZ with NAT destination rules (port forwarding)
# Useful Commands and Instructions 
## Remove your static route from rw01
The first step towards hardening your network in this lab is to remove the static route to the DMZ (as seen on rw01 via the `ip route` command). 
 
If you run `ip route` prior to making any changes, you'll notice that the route to the DMZ is listed: 
```
172.16.50.0/29 via 10.0.17.11X dev ens160 proto static metric 100
``` 
In order to remove this static route, we need to run the following (Make sure to replace the `X` with your IP address):
```
sudo ip route del 172.16.50.0/29 via 10.0.17.11X dev ens160
``` 
If you run `ip route` again, you should see that the static route has been removed. 
## Port Forwarding 
It's time to add a NAT destination rule so any traffic coming to our firewall's WAN/eth0 interface (via port 80) will be forwarded to web01. This will be done on fw01 using another firewall configuration command, much like lab 4.1.
```
configure
```
```
set nat destination rule 10 description "HTTP->WEB01"
```
```
set nat destination rule 10 destination port 80
```
```
set nat destination rule 10 inbound-interface eth0
```
```
set nat destination rule 10 protocol tcp
```
```
set nat destination rule 10 translation address 172.16.50.3
```
```
set nat destination rule 10 translation port 80
```
```
commit
```
```
save
```
Use the following to check the configuration:
```
show nat destination rule 10
```
When you `curl` the eth0 interface IP from rw01, you should see web01 now! 
## The Jump Box
![screenshot03_10_03_2022](https://user-images.githubusercontent.com/71037439/193614590-bb7825e6-80f6-457b-9d96-5538d206b668.PNG)
 
Our next step is to set up and configure a new system, jump. 
 
Step 1 (as always) is to set the network adapter appropriately--in this case, jump needs to be set to the DMZ network. Once that's complete, power on the box and sign in using default credentials. Keep in mind when networking this box that it's an Ubuntu box, and therefore requires that we use `netplan` as opposed to a CentOS setup such as `nmtui`. 
 
Ubuntu uses netplan as its default network manager-- in order to configure the IP address, we will need to `cd` out of the home directory.
```
cd /etc/netplan
``` 
If you run `ls /etc/netplan` you can determine the file name of the config file (it will be a .yaml file). 
 
The next step is to create a backup of the default config file using `cp`.  
```
sudo cp /etc/netplan/01-network-manager-all.yaml 01-network-manager-all.yaml.bak
``` 
**Note that this file name will likely be different, and should be accounted for** 
 
Use a file editor to edit the config file: 
```
vi /etc/netplan/01-network-manager-all.yaml
``` 
Replace the information within the file with the correct information, configured to fit the network you are working with. Here is a screenshot as an example.  
 
![screenshot04_10_03_2022](https://user-images.githubusercontent.com/71037439/193618825-9a7fef26-1173-4e15-88cd-9d487fb775f0.PNG)

Save + close the file, and then test the configuration by running the following: `netplan try`. If this is validated by the system, apply the changes with `netplan apply`. Run `ip addr` again to ensure changes were applied.  
 
Set the hostname: First, show the current hostname:
```
hostnamectl
```
```
sudo hostnamectl set-hostname jump
```
Edit the `/etc/hosts` file and replace any existing computer hostname with the new hostname. Then reboot the system.
 
Now we need to lock down accounts. Let's change the default password for the default user from root:
```
passwd [USER]
```
You'll be prompted to enter and then re-enter the new password for that user.
## Firewalls and SSH 
### Return to fw01 and change the LAN-TO-DMZ firewall rules to ensure that mgmt01 can SSH into any server on the DMZ
```
configure
```
```
set firewall name LAN-to-DMZ rule 20 description "SSH from mgmt01 to DMZ"
```
```
set firewall name LAN-to-DMZ rule 20 action accept
```
```
set firewall name LAN-to-DMZ rule 20 destination port 22
```
```
set firewall name LAN-to-DMZ rule 20 protocol tcp
```
```
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
```
```
commit
```
```
save
```
### fw01 should only be listening for SSH on the LAN interface, not on all of them
If you run the command below right now, you should see that the listen address is set to 0.0.0.0 (all addresses).
```
show service ssh
```
In order to change this, we need to reconfigure the ssh service:
```
set service ssh listen-address 172.16.150.2
```
```
del service ssh listen-address 0.0.0.0
```
```
commit
```
```
save
```
You should run `show service ssh` again to see if the listen address has been changed appropriately. Like with most things in vyos, adding an address won't overwrite an existing address, it'll append the new address to the existing list. That is why we need to delete the existing `listen-address`.
## Key Generation on rw01
Now it's time to create a keypair for SSH access to jump. On rw01, make sure to create a unique name and add a comment to indicate the purpose. It's important to add a passphrase as well. 
```
ssh-keygen -t rsa -C "Key for SSH access to jump-[USER]"
```
You'll be prompted to enter a file in which to save the key, use something to do with the jump box so it's well organized. Enter a passphrase when prompted, and you should get a message stating where the public key has been saved. With the setup I have, the keys are stored in the home directory.
 
### Transferring the public key from rw01 to [user]-remote 
Back on the jump box, we need to create a new user and then copy over the public key that was just created from rw01 so they can authenticate without a password. 
```
sudo adduser [USER]-remote --passwordless-user
```

In order for the file to be stored under the new user, we need to make a directory and add a file to copy the public key to. From the ~ dir as the new user on jump:
```
mkdir .ssh
```
Then create an empty file called "authorized_keys" inside that newly created directory
```
touch authorized_keys
```
 
Now use mgmt01 and open two different terminal windows and SSH into both rw01 and the jump box. On the window that is logged in as the rw01 user that generated the keypair, `cat` the public key. Copy the full results to your clipboard, and then on the other window that is SSH'd into jump and logged in as the new user that was just created, navigate to `.ssh` and open "authorized_keys" with your preferred file editor. Paste the contents of the clipboard into the file, and `:wq` back out. This should have efficiently transferred the public SSH key from rw01 to [user]-jump via existing firewall rules. 
 
Another step that needs to occur is that we need to ensure that ownership of this created directory and the "authorized_keys" file is under the newly created user. Use the following for both the directory and the file, it's a good idea to specify the full path! (Note that this was done from root).
```
chmod -R go= /home/[USERNAME]/.ssh
```
The following only needs to be done if you're operating as root to ensure that the user owns the information:
```
chown -R [USERNAME]:[USERNAME] /home/[USERNAME]/.ssh
```

To ensure permissions are correct, use the following on the client:
```
chmod 700 .ssh
```
```
chmod 600 .ssh/authorized_keys
``` 
 
***Edit I did to rw01 for testing purposes, this note is here in case I need to undo this action:***
  
```
sudo vi /etc/ssh/sshd_config
```
Uncommented the line on password authentication and set to "no". Then restarted ssh service. 
   
What I'm testing with:
```
ssh -i jumpkey parker-remote@10.0.17.19
```
Currently receiving the following error:
```
parker-remote@10.0.17.19: Permission denied (publickey) .
```
## Port Forward TCP/22 -> Jump
### Create a port forward for tcp/22 on fw01 and have it redirected to jump
This next step is to port forward port 22/tcp traffic to the jump box. On fw01, run the following:
```
configure
```
```
set nat destination rule 15 description "SSH->JUMP"
```
```
set nat destination rule 15 destination port 22
```
```
set nat destination rule 15 protocol tcp
```
```
set nat destination rule 15 inbound-interface eth0
```
```
set nat destination rule 15 translation address 172.16.50.4
```
The address above should be the IP for your jumpbox!
```
set nat destination rule 15 translation port 22
```
```
commit
```
```
save
``` 
### Adjust WAN-TO-DMZ to allow SSH from WAN into jump
Now we need to adjust the network firewall so that we can SSH from the WAN into the jump box
Check the WAN-to-DMZ network firewall rules first to make sure we add a rule with the correct number first:
```
show firewall name WAN-to-DMZ
```
In my case, I only had a rule 1 and rule 10, so I'll make this rule number 15.
```
set firewall name WAN-to-DMZ rule 15 description "SSH from WAN to jump"
```
```
set firewall name WAN-to-DMZ rule 15 action accept
```
```
set firewall name WAN-to-DMZ rule 15 destination port 22
```
```
set firewall name WAN-to-DMZ rule 15 protocol tcp
```
```
set firewall name WAN-to-DMZ rule 15 destination address 172.16.50.4
```
```
commit
```
```
save
```
This should ensure that SSH connections coming from the WAN can reach the jump box (172.16.50.4). 
 
## Create an account for the internal admin
jump needs to be managed via SSH from mgmt01--we need a named administrative user (not the default admin user). 
 
Run the following to configure a named administrative user for the jump box:
 
Check if the user already exists (I'd already created the user, needed to add them to the sudo group though):
```
id [USERNAME]
```
If there aren't any results, or if the permissions need to be changed, run the following as applicable:
```
adduser [USERNAME]
``` 
```
usermod -aG sudo [USERNAME]
``` 
Test to see if the account is properly created with:
```
id [USERNAME]
``` 
## Wazuh agent on Jump
The last step in this lab is to install a Wazuh agent on jump. When it's completed, you should be able to see the agent from mgmt01. 
### Setting up the firewall rule
The easiest way to set up the firewall rule is to edit the existing rule, creating a range of ports. Port 1514 is already open, so adding 1515 as a range will make it easier to allow communication through the DMZ-to-LAN and LAN-to-MGMT networks. Beyond the notes here, it may be helpful to refer to the earlier instructions involved in setting up the web01 agent!
 
Run the following to open up traffic from the DMZ network to the MGMT network:
From fw01:
```
set firewall name DMZ-to-LAN rule 15 destination port 1514-1515
```
```
commit
```
```
save
```
From fw-mgmt:
```
set firewall name LAN-to-MGMT rule 15 destination port 1514-1515
```
```
commit
```
```
save
```

### Adding the Wazuh agent
Now it's time to use the mgmt01 Wazuh UI to deploy a new agent, navigate to agents and configure as follows:
1. Debian/Ubuntu
3. x86_64
4. 172.16.200.10 (Wazuh server address, in our case, log01)
5. default
6. The next step is a little trickier than with web01 because of the firewall rules. Run this command on your MGMT box: 
```
curl -so wazuh-agent-4.3.7.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.7-1_amd64.deb
```
Once the deb package is available on the MGMT box, the next step is to use SCP to send the deb package to jump via SSH. On MGMT:
 
navigate to the location where the deb package was downloaded (this can be found by using `locate *.deb`), and SCP (consider that this name may look different) the package over to the named user on the jump box:
```
scp wazuh-agent-4.3.7.deb [USERNAME]@[JUMPBOXIPADDRESS]:/home/[USERNAME]
```
Authenticate in order to start the file transfer process. 

Next, use MGMT to SSH into the jump box as the named user and navigate to the file, you should be able to find the deb package.

Run the following on the jump box to configure the deb package we SCP'd over:
```
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' dpkg -i ./wazuh-agent-4.3.7.deb
```
7. Start the Wazuh agent on jump:
```
sudo systemctl daemon-reload
```
```
sudo systemtctl enable wazuh-agent
```
```
sudo systemctl start wazuh-agent
```
On mgmt01, there should be a new agent that has populated. When you click on the agent, you can find the security events associated with the machine. Make sure to refresh if testing in real time!

# Problems and Troubleshooting / Reflection
It took me a while to figure out how to transfer over the public key from rw01 on the WAN to [user]-jump on the DMZ. I was looking at `ssh-copy-id` as a potential option, in addition to adding the public key to my GitHub and using `wget` to add the key to my `authorized_keys` file. This proved ineffective, since I don't have the same internet privileges from [user]-jump due to the firewall rules. I ended up looking at what I'd done in the lab as context for a possible solution, and realized that the firewall traffic allows my management box to SSH to both machines. From there I had the idea to use the terminals to copy and paste the key from two different terminal windows. I needed to also change the ownership of the .ssh directory and "authorized_keys" file in order for the user to authenticate with the public key. I made sure to set the permissions so that the public key was available, and that the user could access and authenticate as a result. The password less authentication is still a work in progress at the moment, and will be resolved shortly.
 
Another somewhat difficult part of the lab was figuring out that I needed to separate the command that pulls the deb package and the one that configures the Wazuh agent--I only needed to pull the deb package onto the MGMT box and then SCP that over to the jump box. Once the deb package was available, I could run the configuration command against it from the jump box in order to add jump as a new agent.