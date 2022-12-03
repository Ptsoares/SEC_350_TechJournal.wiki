# Summary
The goal of this lab is to configure Zeek on the DMZ and MGMT network for network monitoring purposes.
# Helpful Commands & Instructions
Start by changing the network adapters for the new box zeek to DMZ and MGMT, respectively. Keep in mind that you'll need to add a new network adapter in order to configure the second one. 
 
After booting the machine, start by logging in with default credentials, and changing the password for the default user + adding a sudo user. Change the hostname to zeek-[YOURNAME], and then apply a `netplan` configuration that allows for two addresses. 
## Netplan configuration
In order to configure `netplan` with two IPs, we need to change the formatting. See the screenshot below that has two interfaces--checking the interface names with `ip a` is important to make sure that the config is correct. 

![screenshot01_11_21_2022](https://user-images.githubusercontent.com/71037439/203098811-c958ef8f-0fd5-40d8-bad0-f232362f0c81.PNG)

## Firewall rule for install
In order to install the necessary packages onto zeek, we need to open up the firewall temporarily. On edge01:
```
configure
```
```
set firewall name DMZ-to-WAN rule 15 action accept
```
```
set firewall name DMZ-to-WAN rule 15 description "Allow zeek->internet"
```
```
set firewall name DMZ-to-WAN rule 15 source address 172.16.50.3
```
```
set firewall name DMZ-to-WAN rule 15 protocol tcp
```
```
commit
```
```
save
```
## DNS + More Firewall
Now we need to create a DNS entry that points zeek to MGMT IP, and another firewall rule to allow the network time protocol(NTP) on DMZ hosts.
 
Navigate to mgmt02 and open up DNS Manager. Navigate to the domain, right-click, and create a new A record. Add the MGMT network IP for zeek and the hostname--make sure to create the associated PTR record, too. 
 
The next step is to create a firewall rule to allow NTP for the DMZ (DMZ-to-WAN firewall). Return to edge01 and run the following:
```
configure
```
```
set firewall name DMZ-to-WAN rule 20 action accept
```
```
set firewall name DMZ-to-WAN rule 20 description "Allow NTP on DMZ"
```
```
set firewall name DMZ-to-WAN rule 20 destination port 123
```
```
set firewall name DMZ-to-WAN rule 20 protocol udp
```
```
commit
```
```
save
```
## NTP
Back on zeek, it's time to install ntp. 
```
sudo apt-get install ntp
```
The service needs to be enabled following installation so it starts up on boot:
```
systemctl enable ntp
```
Start the service:
```
systemctl start ntp
```
Verify it's working properly:
```
ntpq -p
```
You should see ntp in the list.
## Allowing SSH from mgmt01 to Zeek
On fw-mgmt we need to set up another firewall rule so that mgmt01 can SSH into Zeek.
```
configure
```
```
set firewall name LAN-to-MGMT rule 45 action accept
```
```
set firewall name LAN-to-MGMT rule 45 description "Allow MGMT01->SSH->MGMT"
```
```
set firewall name LAN-to-MGMT rule 45 destination port 22
```
```
set firewall name LAN-to-MGMT rule 45 protocol tcp
```
```
set firewall name LAN-to-MGMT rule 45 source address 172.16.150.10
```
```
commit
```
```
save
```
In the case of this lab, we needed to pivot through the firewall when SSH'ing into Zeek, because there are two different default gateways that are preventing SSH from mgmt01 to Zeek directly. By SSH'ing into edge01 first, then SSH'ing from there to Zeek, you can establish a terminal connection from within the mgmt01 box.
## Installing Zeek
In this case, we're going to install Zeek in an unconventional way--it's going to be pulled from an openuse repository for xUbuntu. Note that this command is specific to the version of Ubuntu you're running (in this case I'm using xUbuntu_22.04):
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
```
```
curl -fsSL https://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/Release.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
```
```
sudo apt update
```
```
sudo apt install zeek
```
Once the install is completed, you might be prompted with a Postfix configuration-- hit "Tab" and select "OK" then "Local only".
### node.cfg
Open `/opt/zeek/etc/node.cfg` with a text editor of choice. You'll need to `sudo` in and comment out the standalone configuration example. We're going to build off of the example clustered configuration. When finished, it should look like this: 

![screenshot02_11_28_2022](https://user-images.githubusercontent.com/71037439/204342085-93fba25d-2443-4ce6-b4a2-df64adc39bd1.PNG)
 
Make sure to run `ip a` to confirm that the network interfaces have the correct names!
### networks.cfg
Open `/opt/zeek/etc/networks.cfg` with a text editor of choice. Delete the existing networks (written in CIDR notation) and replace with the two networks. When finished, it should look like this:
 
![screenshot03_11_28_2022](https://user-images.githubusercontent.com/71037439/204342934-e0b12951-51b4-442f-8280-b0fdc9b0facd.PNG)
### json logging and log rotation
Zeek in its current form is difficult to read--the following action will make it easier to interpret logs effectively. Open `/opt/zeek/share/zeek/site/local.zeek` in a text editor and append the following:
```
@load policy/tuning/json-logs.zeek
``` 
Next, change the log rotation interval in `/opt/zeek/etc/zeekctl.cfg` so that to rotates every 86400 seconds. 
### Adjusting root's PATH
All of the following work should happen as the root user because this needs to be a secure workspace:
 
Open `.profile` as root, and add the following line at the end of the file:
```
export PATH=$PATH:/opt/zeek/bin
``` 
The following were run to confirm that the path was adjusted:
```
pwd
```
This should return "/root"
```
tail -n 1 .profile
```
This should return the line you appended to the file.
```
source .profile
```
This should not return anything.
```
echo $PATH
```
This should show zeek in the path. 
## Deploy the configuration with zeekctl
On Zeek as root, run the following commands to deploy and check the status of the configuration:
```
zeekctl
```
```
deploy
```
```
status
```
## Zeek Local Logs
Navigate to `/opt/zeek/logs`. Remember that you need to be the root user to do so. From here, `ls` will provide you with a list of logs that you can use!
# Troubleshooting
The most important troubleshooting aspect to note in this lab is that because of the netplan configurations, you'll need to SSH to the firewall from mgmt01 before SSHing into zeek. (see the note above in the helpful commands and instructions section) 
 
Additionally, in order to successfully browse the webserver, I needed to adjust the areas where the port was specified as 80 and change it to 443 so that it would accept HTTPS.