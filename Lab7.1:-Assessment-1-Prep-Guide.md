# Lab Summary 
The goal of this assignment is to prepare for the mid-term assessment by planning out the different sections of the assessment and practicing skills that may not have been used so far in this course (review from other courses as well as new content).
# Useful Commands and Instructions 
The first aspect of preparing for the assessment was to backup the firewall configuration commands again and adding them to GitHub:
 
I ran the following on both firewalls via SSH from the MGMT box to pull the relevant commands (note that I reorganized them this time so that dependencies were met):
```
show configuration commands | grep -v "syslog\|ntp\|console\|config\|hw-id\|loopback\|conntrack"
``` 
Note in the command above that unlike in previous iterations, I didn't omit the login configuration--when rebuilding the firewall it's important to change the default password.

# Problems and Troubleshooting 

# Tech Journal Questions 