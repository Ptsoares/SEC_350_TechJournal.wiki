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

# Tech Journal Questions 