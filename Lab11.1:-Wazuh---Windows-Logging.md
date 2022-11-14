# Lab Summary 
The goal of this lab is to set up Windows agents on Wazuh: wks01 and mgmt02
# Useful Commands and Instructions 
On mgmt01, navigate to log01 IP and use the Wazuh user interface to add an agent. Navigate to "agents" -> "Add an agent" -> Select "Windows" -> use the defaults, and copy the PowerShell command. After pasting/running the PowerShell command, copy the command at the bottom of the mgmt01 setup page and run it from the command prompt (as administrator) on the windows box. Once this is done, return to the Wazuh interface and refresh the page. You should see the newly added agent!
# Problems and Troubleshooting 
mgmt02 (and the rest of the MGMT network segment) doesn't have internet access as of the start of this lab--in order to fix this,