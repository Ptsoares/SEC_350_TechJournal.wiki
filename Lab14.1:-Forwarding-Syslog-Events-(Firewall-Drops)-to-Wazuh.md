# Lab Summary 
The goal of this lab is to forward Syslog events (specifically we're looking for firewall drops) to the Wazuh Manager from the firewall.
# Useful Commands and Instructions 
## Configure rsyslog on the **host server**
To start, navigate to an Linux box that's capable of using both rsyslog and can also be a Wazuh client (in this case, I'm using dhcp01 because it already is a Wazuh agent, and Ubuntu comes with rsyslog already installed). From here, you'll need to open `/etc/rsyslog.conf` with:
```
sudo vi rsyslog.conf
```
You should see something similar to the following:
![screenshot01_12_08_2022](https://user-images.githubusercontent.com/71037439/206567674-1a8ddf08-c1de-47d3-b9a5-acca6b5b35ca.PNG)
 
This config file needs to be updated in order for rsyslog to receive log files. Uncomment the udp block in the "modules" section of the config file, so that the file looks like this:
![screenshot02_12_08_2022](https://user-images.githubusercontent.com/71037439/206568566-e137cbc7-4c2f-4a9b-a202-cc162fad3cf1.PNG)
 
Now we need to configure where these logs will be stored. Add the following two lines at the bottom of `rsyslog.conf` to put the incoming remote logs into a specific file location:
```
$template remote-incoming-logs, "/var/log/remote/edge01-parker.log"
*.* ?remote-incoming-logs
```
After this is complete, save and quit out of the config file. Restart rsyslog on the machine:
```
sudo systemctl restart rsyslog
```
## Configure firewall to allow 514/udp traffic to the host server
Because we're sending firewall rules directly from the firewall to the dhcp01 server, we shouldn't need to do anything with the firewall rules!
## Configuring the logging client (VyOS)
Again, navigate to and use vi to edit `/etc/rsyslog.conf`, but this time on your firewall (edge01). Add the new line to the end of the config, as shown below:
![screenshot04_12_08_2022](https://user-images.githubusercontent.com/71037439/206571129-4a365346-924a-4672-994c-aa725e89741f.PNG)
 
Note that this line must reflect the **host server IP address** and you need to ensure you've specified the correct port, and use a second consecutive "@" symbol if you chose to use TCP instead of UDP. 
 
Don't forget to restart rsyslog on the **client server** (the firewall) after making changes.
## Configure the agent to read the syslog output
Navigate back to the **host server** as a root user, and navigate to `/var/ossec/etc/ossec.conf`, and edit the file with a file editor. Right before the last line of the config file, add a block that looks like this:
```
<localfile>
<log_format>syslog</log_format>
<location>/var/log/remote/edge01-parker.log</location>
</localfile>
```
# Problems and Troubleshooting 


https://documentation.wazuh.com/current/cloud-service/your-environment/send-syslog-data.html#rsyslog-on-linux