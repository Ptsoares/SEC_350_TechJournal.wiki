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
# Problems and Troubleshooting 

# Tech Journal Questions 
## Reflection.  What gave you issues in the lab and how did you overcome them?