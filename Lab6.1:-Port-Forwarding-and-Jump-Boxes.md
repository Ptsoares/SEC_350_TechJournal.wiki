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
 
### Transferring the public key from rw01 to [user]-jump 
Back on the jump box, we need to create a new user and then copy over the public key that was just created from rw01 so they can authenticate without a password. 
```
sudo adduser [USER]-jump
```

In order for the file to be stored under the new user, we need to make a directory and add a file to copy the public key to. From the ~ dir as the new user on jump:
```
mkdir .ssh
```
Then create an empty file called "authorized_keys"
```
vi authorized_keys
```
Make sure to `:wq` out of the file to save it as an empty file.
 
Now use mgmt01 and open two different terminal windows and SSH into both rw01 and jump since we just configured the firewall to allow SSH traffic. On the window that is logged in as the rw01 user that generated the keypair, `cat` the public key. Copy the full results to your clipboard, and then on the other window that is SSH'd into jump and logged in as the new user that was just created, navigate to `.ssh` and open "authorized_keys" with your preferred file editor. Paste the contents of the clipboard into the file, and `:wq` back out. This should have efficiently transferred the public SSH key from rw01 to [user]-jump via existing firewall rules.
 
Run the command `ssh-add` on jump to open a connection with the authentication agent.

***Stopped partway through passwordless user section***

# Problems and Troubleshooting 
It took me a while to figure out how to transfer over the public key from rw01 on the WAN to [user]-jump on the DMZ. I was looking at `ssh-copy-id` as a potential option, in addition to adding the public key to my GitHub and using `wget` to add the key to my `authorized_keys` file. This proved ineffective, since I don't have the same internet privileges from [user]-jump due to the firewall rules. I ended up looking at what I'd done in the lab as context for a possible solution, and realized that the firewall traffic allows my management box to SSH to both machines. From there I had the idea to use the terminals to copy and paste the key from two different terminal windows.

# Tech Journal Questions 
## Reflection.  What gave you issues in the lab and how did you overcome them?