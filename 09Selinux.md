  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| 9- Selinux|[10- GnomeShell](./10GnomeShell)|[11- Backup](./11Backup)||  
  
# 9. Selinux  
Noticed (2023/04/24).  
Permissive (permissive) mode can be considered a mode of debugging.  
The Selinux rules are questioned, access errors are recorded in the logs,  
but access will not be blocked.  
When Selinux is disabled (Disabled), access is not limited,  
and nothing is saved in the logs. 

To stop seeing these messages with selinux = permissive.  
`dnf remove troubleshoot`  
Be careful with selinux = enforcing.  
you need to install setroubleshoot.  


See [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux). Chapter 4.2.  
  
## 9.1 Selinux enforcing.  
`vi /etc/crontab`  
Put a "#" at the beginning of the line.  
```  
#@reboot root setenforce 0  
```  
If you have followed the version of my tutorial from the date of April 14, 2023,  
you do not need to delete the already existing accounts.  
  
Delete all test virtual accounts created by Postfixadmin.  
Delete the folders for these accounts.  
cd `/var/vmail/ol26modk.com`  
`ol26modk.com` is the domain for this example.  
  
Stop services on startup.  
`systemctl disable nginx`  
`systemctl disable mariadb`  
`systemctl disable php-fpm`   
`systemctl disable postfix`  
`systemctl disable dovecot`  
  
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
Restart the machine.  
`reboot` ou `init 6`  
  
## 9.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
1-Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
2- Go to the postfixadmin web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  
  
3-Create an email account with postfixadmin.  
You will have an alert message from selinux with the proposal to do :  
`setsebool -P domain_can_mmap_files 1`  
`setsebool -P httpd_can_network_connect 1`  
`setsebool -P httpd_can_sendmail 1`   
`setsebool -P nis_enabled 1`  
Repeat the operation "delete of the account and create of the mail account" until you no longer have any selinux alert messages.  
  
After fixing all selinux alerts.  
Check services.  
```  
systemctl enable --now mariadb   
systemctl status mariadb  
systemctl enable --now httpd  
systemctl status httpd  
systemctl enable --now php-fpm  
systemctl status php-fpm  
systemctl enable --now postfix  
systemctl status  postfix  
systemctl enable --now dovecot  
systemctl status dovecot  
```  
Finally, restart your server.  
`reboot` ou `init 6`  
