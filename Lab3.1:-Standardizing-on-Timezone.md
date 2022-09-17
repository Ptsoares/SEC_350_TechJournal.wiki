# Lab Summary 
The goal of this lab is to synchronize the time zones of the active VMs so that logging is consistent and it's easier to build a timeline of events.
# Useful Commands and Instructions 
## Adding time zones to logs in Ubuntu Linux boxes (ex. rw01)
Open a terminal emulator in your GUI and enter `date`. This should return the current date/time for the machine. 
 
To test if logs are including timestamps, run:
```
logger -t test whattimeisit
```
This can then be checked by running:
```
sudo cat /var/log/syslog | grep whattimeisit
```
After entering your credentials, you should see the time come up, but note that there isn't a time zone specified. To fix this, navigate to rsyslog.conf
```
sudo vi /etc/rsyslog.conf
``` 
Once editing the file, comment out the line that reads:
```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```
After saving and exiting out of the config (`:wq`), use `systemctl` to restart rsyslog to apply the changes. 
 
Run the test above again and this time there should be a time zone attached to the log! 
 
## Adding time zones to logs in CentOS Linux Boxes (ex. web01 and log01)
Like with Ubuntu, open the syslog config file with
```
sudo vi /etc/rsyslog.conf
```
And comment out the same line within the config file as with Ubuntu. Use `systemctl restart rsyslog` to restart the service and apply changes. 
 
Logger is used in the exact same manner too, but note that the command to check for logs in CentOS is `sudo tail /var/log/messages`!
# Problems and Troubleshooting 
While working on this lab, there weren't too many hiccups that occurred, but I did bump into "view only file" warnings when I didn't open config files with `sudo`. This was a quick fix, but it did slow me down a little.