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
If an attempted connection is made again, you should see the DPT (Destination Port) and DST (Destination Address) in the logs. This means that the default drop rule for WAN-to-DMZ via eth0 has been established. 
 
The next step is to allow HTTP traffic from the WAN to the DMZ-based web01 server (do this in configure mode from fw01): 
```
set firewall name WAN-to-DMZ rule 10 action accept
```
```
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
```
```
set firewall name WAN-to-DMZ rule 10 destination port 80
```
```
set firewall name WAN-to-DMZ rule 10 protocol tcp
```
```
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
``` 
This theoretically should allow for a connection, but there's another element that's preventing the connection. The DMZ-to-WAN firewall needs to be explicitly told that authorized connections started in the WAN are allowed back out, hence the following step:
### Allowing Established Connections back out again
Brief review on configuring the webpage:
On web01, navigate to `/var/www/html` and use `sudo vi index.html` to create a index file. Inside this file, write something similar to the following, so that when you test your connection, you should receive a message based on what's included: `Welcome to the web01 page!`
  
Back on fw01, we need to finish the firewall configuration so that the connection can be completed between the WAN and DMZ networks. 

Run the following to open up traffic:
```
configure
```
```
set firewall name DMZ-to-WAN rule 1 action accept
```
```
set firewall name DMZ-to-WAN rule 1 state established enable
```
```
commit
```
```
save
```
Now, when you `curl http://172.16.50.3` (the webserver) from rw01, you'll see the contents of the webpage!
### DMZ and LAN Traffic
Now it's time to create more default firewalls that will be linked to zone policies. On fw01: 
```
configure
```
```
set firewall name DMZ-to-LAN default-action drop
```
```
set firewall name DMZ-to-LAN enable-default-log
```
```
set firewall name LAN-to-DMZ default-action drop
```
```
set firewall name LAN-to-DMZ enable-default-log
```
```
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
```
```
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
```
```
commit
```
```
save
```
Use the following to start debugging firewall issues so that the correct ports can be opened up:
```
tail -f /var/log/messages | grep LAN
```
On web01, effective ways to check and see what ports are being used was to run a test log, and to sign in as an invalid user onto the box. These triggered both `1514/tcp` and `514/udp` to appear as dropped packets in the `/var/log/messages` file on fw01. This means that in order for these services to run, these ports need to be opened up:
### DMZ-to-LAN
In order to open up these ports, the following must be run to configure the firewall:
```
configure
```
```
set firewall name DMZ-to-LAN rule 10 action accept
```
```
set firewall name DMZ-to-LAN rule 10 description "SYSLOG to log01"
```
```
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
```
```
set firewall name DMZ-to-LAN rule 10 destination port 514
```
```
set firewall name DMZ-to-LAN rule 10 protocol udp
```
```
set firewall name DMZ-to-LAN rule 15 action accept
```
```
set firewall name DMZ-to-LAN rule 15 description "wazuh agent to log01"
```
```
set firewall name DMZ-to-LAN rule 15 destination address 172.16.200.10
```
```
set firewall name DMZ-to-LAN rule 15 destination port 1514
```
```
set firewall name DMZ-to-LAN rule 15 protocol tcp
```
```
commit
```
```
save
```
Now it's important to find LAN-to-DMZ traffic that has been dropped that has a SPT=1514. This is a tcp connection, so we need to allow established back through the related firewall (LAN-to-DMZ). We can check this with:
```
cat /var/log/messages | grep LAN-to-DMZ | grep "SPT=1514"
```
With this information we can determine what the destination address and destination port is, and set up a returning firewall rule:
```
configure
```
```
set firewall name LAN-to-DMZ rule 1 action accept
```
```
set firewall name WAN-to-LAN rule 1 state established enable
```
```
commit
```
```
save
```

### LAN-to-WAN
This firewall needs to be configured in an open manner so that LAN clients can initiate WAN connections:
```
configure
```
```
set firewall name LAN-to-WAN default-action drop
```
```
set firewall name LAN-to-WAN enable-default-log
```
```
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
```
```
commit
```
```
save
```
```
set firewall name LAN-to-WAN rule 1 action accept
```
```
commit
```
```
save
```
The configuration should look like this after: 

![screenshot07_09_24_2022](https://user-images.githubusercontent.com/71037439/192110307-045a4b30-3521-4433-9566-df32fc8404b1.PNG) 
 
This is great for sending information one direction, but we still need to be able to receive information in order to have a complete connection:
### WAN-to-LAN 
```
configure
```
```
set firewall name WAN-to-LAN default-action drop
```
```
set firewall name WAN-to-LAN enable-default-log
```
```
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
```
```
commit
```
```
save
```
```
set firewall name WAN-to-LAN rule 1 action accept
```
```
set firewall name WAN-to-LAN rule 1 state established enable
```
```
commit
```
```
save
```
### LAN-to-DMZ Continued 
Since there's already a firewall set up, we need to adjust it to allow the appropriate traffic:

Configuring traffic from the LAN to web01:
```
set firewall name LAN-to-DMZ rule 10 action accept
```
```
set firewall name LAN-to-DMZ rule 10 description "LAN to web01"
```
```
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
```
```
set firewall name LAN-to-DMZ rule 10 destination port 80
```
```
set firewall name LAN-to-DMZ rule 10 protocol tcp
```
Configuring traffic from mgmt01 to web01:
```
set firewall name LAN-to-DMZ rule 15 action accept
```
```
set firewall name LAN-to-DMZ rule 15 description "mgmt01 to web01"
```
```
set firewall name LAN-to-DMZ rule 15 source address 172.16.150.10
```
```
set firewall name LAN-to-DMZ rule 15 destination address 172.16.50.3
```
```
set firewall name LAN-to-DMZ rule 15 destination port 22
```
```
set firewall name LAN-to-DMZ rule 15 protocol tcp
```
```
commit
```
```
save
``` 
Configure **DMZ-to-LAN** to allow established connections back through the firewall:
```
set firewall name DMZ-to-LAN rule 1 action accept
```
```
set firewall name DMZ-to-LAN rule 1 state established enable
```
```
commit
```
```
save
```
## Configuring fw-mgmt 
Prior to starting this section, you should be able to do the following:
1. mgmt01 should be able to ping log01
2. You should be able to browse to Wazuh on mgmt01 
### Create LAN and MGMT Zones on fw-mgmt
Assign the proper interfaces:
```
set zone-policy zone LAN interface eth0
```
```
set zone-policy zone MGMT interface eth1
```
Create the firewall zones:
```
set firewall name LAN-to-MGMT default-action drop
```
```
set firewall name LAN-to-MGMT enable-default-log
```
```
set firewall name MGMT-to-LAN default-action drop
```
```
set firewall name MGMT-to-LAN enable-default-log
```
```
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
```
```
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
```
```
commit
```
```
save
```
### LAN-to-MGMT 
Now it's time to configure some of the rules for the LAN-to-MGMT firewall:
```
configure
```
Allows 514/udp from LAN to log01:
```
set firewall name LAN-to-MGMT rule 10 action accept
```
```
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
```
```
set firewall name LAN-to-MGMT rule 10 destination port 514
```
```
set firewall name LAN-to-MGMT rule 10 protocol udp
```
```
set firewall name LAN-to-MGMT rule 10 description "Allow LAN access to log01 via 514/udp"
``` 
Allows 1514/tcp from LAN to log01:
```
set firewall name LAN-to-MGMT rule 15 action accept
```
```
set firewall name LAN-to-MGMT rule 15 destination address 172.16.200.10
```
```
set firewall name LAN-to-MGMT rule 15 destination port 1514
```
```
set firewall name LAN-to-MGMT rule 15 protocol tcp
```
```
set firewall name LAN-to-MGMT rule 15 description "Allow LAN access to log01 via 1514/tcp"
``` 
Allows 443/tcp from mgmt01 on LAN to log01:
```
set firewall name LAN-to-MGMT rule 20 action accept
```
```
set firewall name LAN-to-MGMT rule 20 source address 172.16.150.10
```
```
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
```
```
set firewall name LAN-to-MGMT rule 20 destination port 443
```
```
set firewall name LAN-to-MGMT rule 20 protocol tcp
```
```
set firewall name LAN-to-MGMT rule 20 description "Allow mgmt01 access to log01 via 443/tcp"
``` 
Allows all ICMP to log01 from LAN:
```
set firewall name LAN-to-MGMT rule 25 action accept
```
```
set firewall name LAN-to-MGMT rule 25 destination address 172.16.200.10
```
```
set firewall name LAN-to-MGMT rule 25 protocol icmp
```
```
set firewall name LAN-to-MGMT rule 25 description "Allow ping from LAN to log01"
```
Allows established traffic back through the related firewall:
```
set firewall name LAN-to-MGMT rule 1 action accept
```
```
set firewall name LAN-to-MGMT rule 1 state established enable
```
```
commit
```
```
save
```
### MGMT-to-LAN 
Configure the firewall so that it Allows MGMT to initiate any connection (very much like the LAN-TO-WAN firewall):
```
configure
```
```
set firewall name MGMT-to-LAN rule 1 action accept
```
```
commit
```
```
save
```
# Problems and Troubleshooting 
When I was initially setting up the firewall rules, instead of accounting for all established return traffic I just had the specific port number for the service listed. This was an issue since it was an ephemeral port and would eventually change.  
 
When I was testing to see that mgmt01 could ping log01, I forgot to exit out of an SSH session into web01, and that made it seem like I didn't have any connection until I saw the mistake and exited out of the SSH session back into the mgmt01 console. 
 
It was important to recall that when setting the network zones that the "from" setting and the name should have opposite orders (ex. "MGMT from LAN" is named LAN-to-MGMT) 
# Exporting relevant vyOS commands to a GitHub repository
On both firewalls, you can pull the configuration commands using the following one-liner. From this, you can copy/paste into git or right onto GitHub:
```
show configuration commands | grep -v "syslog\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```
# Tech Journal Questions 
Reflect on this week: 

This week's lab was ultimately a test of troubleshooting skills, and it gave me more insight into using logs and commands such as `tracepath` and `grep` for locating important information within a system. This week I began to get a better understanding of how to navigate through CentOS and Wazuh. SSH and firewall troubleshooting have always been a point of struggle as I worked through earlier curriculum, and this work forced me to find new ways to solve problems and take more time to understand how the systems are interconnected and interdependent. As usual, there were many small things that lead to larger troubleshooting activities, such as the SSH session I'd left open by accident (seen above in troubleshooting). Because of the format of this work, I've become more reliant on the skills I've already learned as opposed to looking for answers online. 
