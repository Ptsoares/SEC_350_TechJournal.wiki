# Lab Summary 
The goal of this lab is to add a web application firewall to web01 and test it.
# Useful Commands and Instructions 
## Adding software to web01
In order to update web01, we need to connect out to the internet (via WAN). At the moment, the connection is restricted, so we need to add a couple firewall rules. One is a permanent rule and one is a temporary rule. See the following for the configuration:
## WAN-to-DMZ
On fw01, we need to add a permanent rule that allows established connections back through the WAN-to-DMZ firewall.
 
Check to see if this firewall rule already exists (it shouldn't, but it saves you time to check just in case):
```
show firewall name WAN-to-DMZ
```
If the rule doesn't exist yet, run the following:
```
configure
```
```
set firewall name WAN-to-DMZ rule 1 action accept
```
```
set firewall name WAN-to-DMZ rule 1 state established enable
```
```
commit
```
```
save
```
## DMZ-to-WAN
Now that we've permanently added a firewall rule, there's a temporary one that we need to set up in order to allow traffic through (but only temporarily while we update):
```
configure
```
```
set firewall name DMZ-to-WAN rule 999 action accept
```
Set the source address to the webserver
```
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
```
```
commit
```
DO NOT SAVE, unless you delete this rule after you've finished your update. The command below will ensure that this rule is only saved in memory and won't be persistent on reboot.
```
exit discard
```
## Adding mod_security, the core rule set and php to web01
Run the following on web01 to install the necessary services (mod_security and the php necessary to make a webshell work):
```
sudo yum install mod_security mod_security_crs install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd -y
```
Restart httpd to apply changes:
```
sudo systemctl restart httpd
```
Check to see that ModSecurity has been installed:
```
sudo httpd -M | grep security2
```
Another check (as root in /var/log):
```
cat error_log | grep ModSecurity
```
### Testing ModSecurity


# Problems and Troubleshooting 
When I was looking for the error_log entries I initially was in the configuration directory for httpd, as opposed to /var/log/... In the case of httpd, the configuration and logs aren't in the same tree, so it won't find the logs if you're in the config directory. Also note that you'll need to be root or use the full filepath as a sudoer in order to access the log data.
# Tech Journal Questions