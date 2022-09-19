# Lab Summary 
The goal of this lab is to manage the network traffic between the WAN, LAN, DMZ, and MGMT.
# Useful Commands and Instructions 
## Prerequisites to starting this lab to mitigate most of the headaches that could potentially happen otherwise
### Networking check-up
1. Ping web01 from rw01
2. rw01 can browse to web01
3. web01 can ping wks01 
 
Consider using the following to open up traffic on wks01:
```
netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol=icmpv4:8,any dir=in action=allow
```
4. web01 can ping log01
5. log01 can ping wks01
6. log01 can ping web01
### Updating VyOS firmware on both firewalls to mitigate a logging flaw
Find the following ISO online: 

**vyos-1.4-rolling-202209130217-amd64.iso**

Copy the address, and use mgmt01 to paste the URL into **both** VyOS boxes:
```
add system image https://s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202209130217-amd64.iso
``` 
Follow all of the defaults for installation, and then reboot VyOS. (Don't forget this needs to happen on **both** firewalls.
## Configuring fw01
Link the firewall zones to interfaces:
```
set zone-policy zone WAN interface eth0
```
```
set zone-policy zone DMZ interface eth1
```
```
set zone-policy zone LAN interface eth2
```
## Configuring Default Drop Rules Across fw01
### WAN and DMZ
Establish the following drop rules:
```
set firewall name WAN-to-DMZ default-action drop
```
```
set firewall name WAN-to-DMZ enable-default-log
```
```
set firewall name DMZ-to-WAN default-action drop
```
```
set firewall name DMZ-to-WAN enable-default-log
```
```
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
```
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
```
```
commit
```
```
save
``` 
Do a quick test and check to see if pinging web01 from rw01 fails, it should.
 
The following command is used to monitor firewall logs:
```
tail -f /var/log/messages | grep WAN
``` 
If an attempted connection is made again, you should see the DPT (Destination Port) and DST (Destination Address) in the logs. This means that the default drop rule for WANT-to-DMZ via eth0 has been established. 
**STOPPED WORK AT DELIVERABLE 1**
### Allowing Established Connections back out again
### DMZ and LAN Traffic
### DMZ-to-LAN
### LAN-to-WAN
### WAN-to-LAN
### DMZ-to-LAN Continued
## Configuring fw-mgmt
### Create LAN and MGMT Zones on fw-mgmt
### LAN-to-MGMT
### MGMT-to-LAN
# Problems and Troubleshooting 

# Tech Journal Questions 