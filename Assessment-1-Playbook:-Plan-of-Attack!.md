# Considerations / Constraints
Several systems in your current environment will be removed the day before the assessment, first thing in the morning.  These include:
* rw01
* fw01
* web01
 
You are on your own for the assessment... open notes and internet, just no open neighbor.
* fw01 has been backed up (fw commands available in the "Code" tab of this repository)
* Make sure to reference the default passwords sheet when setting up the VM
* All VMs in the environment can have one backup a piece to revert to for practicing and/or resetting
* Make use of the network diagram as needed/if applicable
 
## Old box vs. new box IPs
IP Address considerations: The existing IPs don't all cross over cleanly, keep these in mind:
 
* rw01 (WAN, Ubuntu, 10.0.17.19) --> **traveler (WAN, Windows10, reusing rw01 IP!)**
* fw01 (WAN, vyOS, 10.0.17.119, DMZ 172.16.50.2, LAN 172.16.150.2) --> **edge01 (WAN, DMZ, LAN, vyOS, reusing firewall IPs!)**
* web01 (DMZ, CentOS 7, 172.16.50.3) --> **nginx01 (DMZ, Ubuntu, 172.16.50.5)**
* **dhcp01 (new, LAN, Ubuntu, 172.16.150.5)** (Note: DHCP range set to 172.16.150.100-150, make sure to change the wks01 to DHCP from static)

Tasks for practicing (see the Assessment Prep Page):
* passwordless login from windows to a linux system.
* Backup fw01 configuration (note IP address changes for application on edge01)
* nginx webserver setup on Ubuntu
* DHCP on Ubuntu

# Requirements
* All systems should have an accurate hostname.
* All Linux systems should have a named sudo or administrator user.
* The two new ubuntu systems do not have a firewall enabled, this is ok (for now)
* wks1, mgmt01 should be able to surf the internet.
* wks1, mgmt1 should be able to navigate to nginx01
* mgmt01 should be able to ssh to nginx01
* nginx01 should be able to ping log01
* nginx01 and dhcp01 should have wazuh agents installed
* nginx01 should have a custom web page (practice this on jump)
* traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
* traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
* dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
* WKS1 should use dhcp addressing
* edge01 should log kernel events (Setup syslog?)

# Hints & Tips from the Professor
* You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.
* Get all communications working BEFORE creating zones and locking down the firewalls.  It's terribly difficult to debug both services and network firewalls at the same time.
* Make sure to link your firewalls to the appropriate From and To zones.
* Make sure you have the correct netmask on all Linux systems.
* --permanent flag on centos firewall configurations, reload after change.
* Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…).
* Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
* Check every VM's network settings to make sure they are on the correct segment.
* Don't forget to look at /var/log/messages to debug firewall issues.
* Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.

# Networking/Config information for reference in new network
| Hostname | Operating System | Network | IP Address(es) | Subnet Mask | Default Gateway |
| :------: | :--------------: | :-----: | :------------: | :---------: | :-------------: |
| traveler | Windows 10 | WAN | 10.0.17.205 | 255.255.255.0 (/24) | 10.0.17.2 |
| edge01 | vyOS | WAN (eth0) | 10.0.17.119 | 255.255.255.0 (/24) | 10.0.17.2 |
| edge01 | vyOS | DMZ (eth1) | 172.16.50.2 | 255.255.255.248 (/29) | 10.0.17.2 |
| edge01 | vyOS | LAN (eth2) | 172.16.150.2 | 255.255.255.0 (/24) | 10.0.17.2 |
| jump | Ubuntu | DMZ | 172.16.50.4 | 255.255.255.248 (/29) | 172.16.50.2 |
| nginx01 | Ubuntu | DMZ | 172.16.50.5 | 255.255.255.248 (/29) | 172.16.50.2 |
| wks01 | Windows 10 | LAN | DHCP | 255.255.255.0 (/24) | 172.16.150.2 |
| mgmt01 | Ubuntu | LAN | 172.16.150.10 | 255.255.255.0 (/24) | 172.16.150.2 |
| dhcp01 | Ubuntu | LAN | 172.16.150.5 | 255.255.255.0 (/24) | 172.16.150.2 |
| fw-mgmt | vyOS | LAN (eth0) | 172.16.150.3 | 255.255.255.0 (/24) | -- |
| fw-mgmt | vyOS | MGMT (eth1) | 172.16.200.2 | 255.255.255.240 (/28) | 172.16.150.3 |
| log01 | CentOS 7 | MGMT | 172.16.200.10 | 255.255.255.240 (/28) | 172.16.200.2 |
| mgmt02 | Windows Server 2016 | MGMT | 172.16.200.11 | 255.255.255.240 (/28) | 172.16.200.2 |
 
# Network Diagram
![screenshot01_10_24_2022](https://user-images.githubusercontent.com/71037439/197446572-f8ad8375-5cdc-4366-9b9a-1c2c1389009c.PNG) 
 
# **Assessment Triage Process**
## Network Interfaces: vSphere
* Refer to the network map and/or config table for setting each VM to the proper interface (edge01, nginx01, dhcp01, traveler)
## Hostnames, Networking Boxes: vyOS configure, Netplan, and Control Panel
* Refer to the network configuration table to set up new boxes, see links below for vyOS (edge01) & netplan (nginx01, dhcp01) configs
```
set system host-name 'edge01-parker'
set system name-server '10.0.17.2'
set system login user vyos authentication plaintext-password '[PASSWORD]'
commit
save
```
* vyOS setup commands [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab1.1:-Routing-and-DMZ#routing-vyos)
* change vyOS password using reference [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab2.1:-Syslog-Organization-on-log01#how-to-change-the-default-password-in-vyos)
* Might want to [update the vyOS firmware](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab4.1:-Network-Firewalls-1#updating-vyos-firmware-on-both-firewalls-to-mitigate-a-logging-flaw) too
* netplan setup format [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab7.1:-Assessment-1-Prep-Guide#setting-up-nginx-web-server-on-practice)
* Don't forget [Windows](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab3.2:-Segmentation#configuring-wks01) (traveler) and allowing ICMP packets because of the host firewall
## Admin/Sudo Users (All Linux boxes)
* Configure sudo user [USERNAME] on nginx01 and dhcp01, all existing boxes have sudo user already. Reference commands for setup on Ubuntu [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab1.1:-Routing-and-DMZ#change-password-of-default-user-and-added-new-sudouser-to-xubuntu-machine)
## Firewall setup to enable internet and traverse boxes
* All the vyOS commands that need to be copied into edge01 in order, available below: 
```
set interfaces ethernet eth0 address '10.0.17.119/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'PARKER-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'PARKER-LAN'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service ssh listen-address '172.16.150.2'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
commit
save
set nat destination rule 10 description 'HTTP->NGINX01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.5'
set nat destination rule 10 translation port '80'
set nat destination rule 15 description 'SSH->JUMP'
set nat destination rule 15 destination port '22'
set nat destination rule 15 inbound-interface 'eth0'
set nat destination rule 15 protocol 'tcp'
set nat destination rule 15 translation address '172.16.50.4'
set nat destination rule 15 translation port '22'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 15 description 'NAT FROM LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '172.16.150.0/24'
set nat source rule 15 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM MGMT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.200.0/28'
set nat source rule 20 translation address 'masquerade'
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
commit
save
```
## DHCP setup (.100 to .150) & enabling on wks01
* Refer to the process completed during practice [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab7.1:-Assessment-1-Prep-Guide#setting-up-a-dhcp-server-on-an-ubuntu-box). IP is the same, so transferring information is straightforward
## Nginx setup & custom web page
* Refer to the process completed during practice [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab7.1:-Assessment-1-Prep-Guide#setting-up-nginx-web-server-on-practice). IP is NOT the same, so keep in mind when configuring, look at network map
## Setup syslog on edge01
* Refer to the earlier lab [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab2.1:-Syslog-Organization-on-log01#adjust-the-vyos-configuration-to-send-authentication-messages-from-fw01-to-log01), IPs SHOULD be the same, log01 is supposed to be untouched
## Jump box setup (Traveler nav. --> edge01 WAN IP --> nginx01 custom test page
* Refer to the jump box lab [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab6.1:-Port-Forwarding-and-Jump-Boxes#port-forwarding), but keep in mind that we're using a Windows box now
## Traveler SSH key based authentication with Jump
* Refer to the process completed during practice [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab7.1:-Assessment-1-Prep-Guide#passwordless-ssh-from-windows-to-a-linux-box). IPs are NOT the same, so keep in mind when configuring
## Configure/add Wazuh Agents onto nginx01 and dhcp01
* Refer to the notes [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab6.1:-Port-Forwarding-and-Jump-Boxes#wazuh-agent-on-jump) from adding the jump box as an agent, since both of these boxes are Ubuntu as well. Watch the IP ADDRESSES
## Build firewall rules to route LAN devices (wks01, mgmt01) out to internet and webserver (should've been in firewall setup already, double check)
* Look for firewall rules from LAN to DMZ specific to the webserver
## Ensure that mgmt01 can SSH nginx01 (open 22/tcp & established connections through LAN to DMZ)
* See the allow SSH example [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab6.1:-Port-Forwarding-and-Jump-Boxes#return-to-fw01-and-change-the-lan-to-dmz-firewall-rules-to-ensure-that-mgmt01-can-ssh-into-any-server-on-the-dmz)
## Allow ICMP from nginx01 (DMZ) to log01 (MGMT)
* See the ICMP allow firewall rule [here](https://github.com/Ptsoares/SEC_350_TechJournal/wiki/Lab4.1:-Network-Firewalls-1#lan-to-mgmt), note that the firewall zone is wrong, so check firewall names and IPs, etc.
## Lockdown firewall (declare firewall zones)
* Utilize the remaining firewall commands shown below: 
```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'SYSLOG to log01'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '514'
set firewall name DMZ-to-LAN rule 10 protocol 'udp'
set firewall name DMZ-to-LAN rule 15 action 'accept'
set firewall name DMZ-to-LAN rule 15 description 'wazuh agent to log01'
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 15 destination port '1514-1515'
set firewall name DMZ-to-LAN rule 15 protocol 'tcp'
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 description 'LAN to nginx01'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.5'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall name LAN-to-DMZ rule 15 action 'accept'
set firewall name LAN-to-DMZ rule 15 description 'mgmt01 to nginx01'
set firewall name LAN-to-DMZ rule 15 destination address '172.16.50.5'
set firewall name LAN-to-DMZ rule 15 destination port '22'
set firewall name LAN-to-DMZ rule 15 protocol 'tcp'
set firewall name LAN-to-DMZ rule 15 source address '172.16.150.10'
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'SSH from mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall name LAN-to-DMZ rule 25 action 'accept'
set firewall name LAN-to-DMZ rule 25 description 'Allow HTTP to mgmt01'
set firewall name LAN-to-DMZ rule 25 destination address '172.16.50.5'
set firewall name LAN-to-DMZ rule 25 destination port '80'
set firewall name LAN-to-DMZ rule 25 protocol 'tcp'
set firewall name LAN-to-DMZ rule 25 source address '172.16.150.10'
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to nginx01 HTTP'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall name WAN-to-DMZ rule 15 action 'accept'
set firewall name WAN-to-DMZ rule 15 description 'SSH from WAN to jump'
set firewall name WAN-to-DMZ rule 15 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 15 destination port '22'
set firewall name WAN-to-DMZ rule 15 protocol 'tcp'
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 state established 'enable'
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'
commit
save
```
## Testing & troubleshooting
* Remember to use syslog, check firewall rules, run ping tests, and double check ports/services that are allowed