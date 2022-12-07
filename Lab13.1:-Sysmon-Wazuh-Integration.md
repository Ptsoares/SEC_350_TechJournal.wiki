# Lab Summary 
The goal of this lab is to integrate a Sysmon feed into Wazuh from a Windows box (in this case I used mgmt02). This will be used to capture events and then be able to see them in Wazuh.
# Useful Commands and Instructions 
## Setting up Sysmon on the Windows box
In order to utilize specific alerts, we need to use the following `sysconfig.xml` file--pay special attention to the version number, as it initially prevented me from running the config when it was set to the default:
```
<Sysmon schemaversion="4.83">
 <HashAlgorithms>md5</HashAlgorithms>
 <EventFiltering>
 <!--SYSMON EVENT ID 1 : PROCESS CREATION-->
 <ProcessCreate onmatch="include">
 <Image condition="contains">powershell.exe</Image>
 </ProcessCreate>
 <!--SYSMON EVENT ID 2 : FILE CREATION TIME RETROACTIVELY CHANGED IN THE FILESYSTEM-->
 <FileCreateTime onmatch="include"></FileCreateTime>
 <!--SYSMON EVENT ID 3 : NETWORK CONNECTION INITIATED-->
 <NetworkConnect onmatch="include"></NetworkConnect>
 <!--SYSMON EVENT ID 4 : RESERVED FOR SYSMON STATUS MESSAGES, THIS LINE IS INCLUDED FOR DOCUMENTATION PURPOSES ONLY-->
 <!--SYSMON EVENT ID 5 : PROCESS ENDED-->
 <ProcessTerminate onmatch="include"></ProcessTerminate>
 <!--SYSMON EVENT ID 6 : DRIVER LOADED INTO KERNEL-->
 <DriverLoad onmatch="include"></DriverLoad> 
 <!--SYSMON EVENT ID 7 : DLL (IMAGE) LOADED BY PROCESS-->
 <ImageLoad onmatch="include"></ImageLoad>
 <!--SYSMON EVENT ID 8 : REMOTE THREAD CREATED-->
 <CreateRemoteThread onmatch="include"></CreateRemoteThread>
 <!--SYSMON EVENT ID 9 : RAW DISK ACCESS-->
 <RawAccessRead onmatch="include"></RawAccessRead> 
 <!--SYSMON EVENT ID 10 : INTER-PROCESS ACCESS-->
 <ProcessAccess onmatch="include"></ProcessAccess>
 <!--SYSMON EVENT ID 11 : FILE CREATED-->
 <FileCreate onmatch="include"></FileCreate>
 <!--SYSMON EVENT ID 12 & 13 & 14 : REGISTRY MODIFICATION-->
 <RegistryEvent onmatch="include"></RegistryEvent>
 <!--SYSMON EVENT ID 15 : ALTERNATE DATA STREAM CREATED-->
 <FileCreateStreamHash onmatch="include"></FileCreateStreamHash> 
 <PipeEvent onmatch="include"></PipeEvent>
 </EventFiltering>
</Sysmon>
```
Copy this into a text file and save it under the name `sysconfig.xml` on the Wazuh agent--make sure you know the filepath, it'll be used later. 

On your Windows 10 box, start by [downloading Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon). Make sure to extract the zipped file.
 
Once this is downloaded, run `cmd` as an Administrator and navigate to the download location for Sysmon. From here, run the program with the following command, replacing the bracketed information with the file path of your sysconfig.xml file:
```
Sysmon64.exe -accepteula -i [PATH_TO_FILE]
```
This will run the executable, install Sysmon, and accept the end-user license agreement (EULA). You should see that Sysmon was installed and started. If you navigate to "Windows Event Logs" in the search bar, you should be able to find the "Windows Logs" and the respective folders titled "Application" "Security" and "System". Also note that the Sysmon logs can be located in `C:\Windows\System32\winevt\Logs\`
## Generating a testing environment
In the context of this lab, we're using PowerShell to test that Wazuh is picking up the Sysmon event logs that show PowerShell activity--so there's nothing new that needs to be installed for this test to be implemented!
## Configuring Wazuh to collect Sysmon events
Since there's already a Wazuh agent installed and running on the Windows 10 box, the agent just needs to be set up to monitor the Sysmon events. Locate the configuration file at `C:\Program Files (x86)\ossec-agent\ossec`, and insert the following information in the bottom of the config (before the closing characters) and save the config file:
```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
You'll need to restart the agent to apply the changes--because it was a hassle to restart the individual agent, I simply restarted my Windows box to apply the changes. 

To access the Sysmon logs locally from the Windows box, navigate to the "event viewer" and look under **Applications and Services Logs** > **Microsoft** > **Windows** > **Sysmon**"

You should be able to see Sysmon logs populating with notifications that PowerShell is being run locally--now we need to configure the Wazuh Manager to report these logs:
## Configuring the Wazuh Manager
Start by opening Wazuh Manager within your mgmt01 box--navigate to "rules", and include the following rule in your rule list in the local rules:
```
<group name="sysmon,">
 <rule id="255000" level="12">
 <if_group>sysmon_event1</if_group>
 <field name="sysmon.image">\\powershell.exe||\\.ps1||\\.ps2</field>
 <description>Sysmon - Event 1: Bad exe: $(sysmon.image)</description>
 <group>sysmon_event1,powershell_execution,</group>
 </rule>
</group>
```
Make sure to restart the Wazuh Manager so that the changes can be applied--by running PowerShell on your Windows machine, you should get a level 12 (high priority) alert on Wazuh under the security events for that system via Sysmon.
# Problems and Troubleshooting 
I had issues initially with the version number in the sysconfig.xml file, so changing the version number is critical to this working as expected. Make sure to run `NET STOP WazuhSvc` and `NET START WazuhSvc` from the Wazuh agent whenever you need to restart the Wazuh agent. 
