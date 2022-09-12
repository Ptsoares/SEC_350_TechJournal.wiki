# Lab Summary 
The goal of this lab is to install, configure, and test the operation of Wazuh.
# Useful Commands and Instructions 
## Single node installation of Wazuh:
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
**Note: that character next to the lowercase "s" in the command is a capital "O", not a zero**  
 
### Resetting the Wazuh admin password in case it wasn't recorded after following the single-node install 
Download the password change script provided by Wazuh (Documentation available [here](https://documentation.wazuh.com/current/user-manual/securing-wazuh/wazuh-indexer.html#:~:text=To%20change%20the%20password%20for,will%20generate%20a%20random%20one.)):
```
curl -so wazuh-passwords-tool.sh https://packages.wazuh.com/4.3/wazuh-passwords-tool.sh
```
Change the password of the "admin" user:
```
bash wazuh-passwords-tool.sh -u [USER] -p [PASSWORD]
```
The script should run and return two lines of output.
### log01 firewall configuration
Use firewall-cmd to open up these ports:
```
firewall-cmd --add-port=1515/tcp --permanent --zone=public
```
```
firewall-cmd --add-port=1514/tcp --permanent --zone=public
```
```
firewall-cmd --add-port=514/tcp --permanent --zone=public
```
```
firewall-cmd --add-port=514/udp --permanent --zone=public
```
**Note that this is a udp port, the previous port 514 was tcp**
```
firewall-cmd --add-port=55000/tcp --permanent --zone=public
```
```
firewall-cmd --add-port=443/tcp --permanent --zone=public
```
Then reload the firewall to apply changes.
```
firewall-cmd --reload
```
Run the following to confirm that all of the ports have been added successfully:
```
firewall-cmd --list-all
``` 
## Transition log01 out of the DMZ and into the LAN
Start by changing the network adapter for log01 from the DMZ network to the LAN network. 

On log01, use `nmtui` to change the static IP address from the DMZ network to the LAN network. In the case for this lab, the third octet in the IP address is changing from `.50` to `.150`. Be aware that the subnet also needs to change, from `/29` to `/24`, and the gateway and DNS server address need to be adjusted accordingly. 
 
Run `systemctl restart network` to ensure that the changes have been applied, and it's always a good idea to test the connectivity with a few pings. 
### Change web01 syslog configuration to point to the new IP 
On web01, edit the configuration file with
```
vi /etc/rsyslog.d/sec350.conf
```
Once in the file, use `i` to insert into the file. Change the addresses to reflect the new network (use .150 for the third octet instead of .50 in the context of this lab). Don't forget to use `:wq` to save and exit out of the configuration file. 

### Change vyos syslog configuration to point to the new IP
On fw01 (or equivalent, since this is now my third firewall due to a troubleshooting issue explained in the previous lab), edit the syslog config to reflect the network changes similarly to the process above: 
```
configure
```
```
delete system syslog host 172.16.50.5
```
```
commit
```
```
save
```
```
set system syslog host 172.16.150.5 facility authpriv level info
```
```
commit
```
```
save
``` 
## Wazuh/OSSEC Agent on web01 
Now it's time to use the mgmt01 Wazuh UI to deploy a new agent, navigate to agents and configure as follows:
1. Redhat/CentOS
2. CentOS 6 or higher
3. x86_64
4. 172.16.150.5
5. default
6. Run this command on your web01 server: 
```
sudo WAZUH_MANAGER='[fw01ADDRESS]' WAZUH_AGENT_GROUP='default' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.7-1.x86_64.rpm
```
7. Start the Wazuh agent on web01:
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
# Problems and Troubleshooting 
After running the `curl` and configuring `firewall-cmd`, I was unable to access the web interface for Wazuh through mgmt01. I checked to ensure that there was internet connection on mgmt01, and I went through a series of checks to ensure that the necessary ports were opened and persistent on log01. The Ubuntu box didn't have ufw active (checked using `sudo ufw status`), and rebooting each box in case changes weren't applied didn't work either. `traceroute` and `ping`s returned positive results, meaning that I had a connection to the target IP from mgmt01. I installed WireShark to examine the network traffic, and it reflected the browser issue. Ultimately the problem was that Google Chrome doesn't automatically use HTTPS, so when I prepended "https://" to the desired IP I was able to successfully connect.