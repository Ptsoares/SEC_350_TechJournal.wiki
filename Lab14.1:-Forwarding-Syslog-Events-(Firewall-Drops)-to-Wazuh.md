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
$template remote-incoming-logs, "/var/log/remote/%HOSTNAME%".log
*.* ?remote-incoming-logs
```
After this is complete, save and quit out of the config file. Restart rsyslog on the machine:
```
sudo systemctl restart rsyslog
```
## Configure firewall to allow 514/udp traffic to the **host server**
# Problems and Troubleshooting 


https://documentation.wazuh.com/current/cloud-service/your-environment/send-syslog-data.html#rsyslog-on-linux