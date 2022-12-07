# Lab Summary 
The goal of this lab is to integrate a Sysmon feed into Wazuh from a Windows box (in this case I used mgmt02). This will be used to capture events and then be able to see them in Wazuh.
# Useful Commands and Instructions 
## Setting up Sysmon on the Windows box
On your Windows 10 box, start by [downloading Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon). Make sure to extract the zipped file.
 
Once this is downloaded, run `cmd` as an Administrator and navigate to the download location for Sysmon. From here, run the program with:
```
Sysmon64.exe -i -accepteula
```
This will run the executable, install Sysmon, and accept the end-user license agreement (EULA). You should see that Sysmon was installed and started. If you navigate to "Windows Event Logs" in the search bar, you should be able to find the "Windows Logs" and the respective folders titled "Application" "Security" and "System". Also note that the Sysmon logs can be located in `C:\Windows\System32\winevt\Logs\`
## Generating a testing environment
In the context of this lab, we're using PuTTY to test that Wazuh is picking up the Sysmon event logs that show PuTTY activity.
 
Simply searching for "PuTTY" will bring up the site where you can install PuTTy, and you'll need to go through a short installation wizard.
## Configuring Wazuh to collect Sysmon events
Since there's already a Wazuh agent installed and running on the Windows 10 box, the agent just needs to be set up to monitor the Sysmon events. Locate the configuration file at `C:\Program Files (x86)\ossec-agent\ossec`, and insert the following information in the "log analysis" block and save the config file:
```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
You'll need to restart the agent to apply the changes--because it was a hassle to restart the individual agent, I simply restarted my Windows box to apply the changes. 

To access the Sysmon logs locally from the Windows box, navigate to the "event viewer" and look under **Applications and Services Logs** > **Microsoft** > **Windows** > **Sysmon**"
# Problems and Troubleshooting 

# Tech Journal Questions
