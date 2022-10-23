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
 
## Old box vs. new box IPs:
IP Address considerations: The existing IPs don't all cross over cleanly, keep these in mind:
 
* rw01 (WAN, Ubuntu, 10.0.17.19) --> **traveler (WAN, reusing rw01 IP!)**
* fw01 (WAN 10.0.17.119, DMZ 172.16.50.2, LAN 172.16.150.2) --> **edge01 (reusing firewall IPs!)**
* web01 (DMZ 172.16.50.3) --> **nginx (DMZ 172.16.50.5)**
* **dhcp (new, LAN 172.16.150.5)** (Note: DHCP range set to 172.16.150.100-150, make sure to change the wks01 to DHCP from static)

Tasks for practicing (see the Assessment Prep Page):
* passwordless login from windows to a linux system.
* Backup fw01 configuration (note IP address changes)
* nginx webserver setup on Ubuntu
