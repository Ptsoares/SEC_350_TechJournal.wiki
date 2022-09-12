# Lab Summary 
The goal of this lab is to install, configure, and test the operation of Wazuh.
# Useful Commands and Instructions 
## Single node installation of Wazuh:
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
**Note: that character next to the lowercase "s" in the command is a capital "O", not a zero** 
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
# Problems and Troubleshooting 
After running the `curl` and configuring `firewall-cmd`, I was unable to access the web interface for Wazuh through mgmt01. I checked to ensure that there was internet connection on mgmt01, and I went through a series of checks to ensure that the necessary ports were opened and persistent on log01. The Ubuntu box didn't have ufw active (checked using `sudo ufw status`), and rebooting each box in case changes weren't applied didn't work either. `traceroute` and `ping`s returned positive results, meaning that I had a connection to the target IP from mgmt01. I installed WireShark to examine the network traffic, and it reflected the browser issue. Ultimately the problem was that Google Chrome doesn't automatically use HTTPS, so when I prepended "https://" to the desired IP I was able to successfully connect.