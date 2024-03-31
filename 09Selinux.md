  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| 9- Selinux|[10- GnomeShell](./10GnomeShell)|[11- Backup](./11Backup)||  
  
# 9. Selinux  
Noticed (2024/04/31).  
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
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Put selinux enforcing.  
`setenforce 1`  
  
Stop services.  
`systemctl stop  nginx`  
`systemctl stop  mariadb`  
`systemctl stop  php-fpm`   
`systemctl stop  postfix`  
`systemctl stop  dovecot`  
  
 ## 9.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 9.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  


#### 9.2.2  Go to the postfixadmin web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  

Example:  
``` 
When you should report this as a bug.
   You can generate a local policy module to allow this access.
   Do
   allow this access for now by executing:
   # ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm
   # semodule -X 300 -i my-phpfpm.pp
```  
You must do.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm 
```  
The answer will be.   
``` 
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i my-phpfpm.pp
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  
#### 9.2.3  Create an email account with postfixadmin.  
You will have an alert message from selinux with the proposal to do :  
Example :  
```  
`setsebool -P domain_can_mmap_files 1`  
`setsebool -P httpd_can_network_connect 1`  
`setsebool -P httpd_can_sendmail 1`   
`setsebool -P nis_enabled 1`  
```  
Repeat the operation "delete of the account and create of the mail account" until you no longer have any selinux alert messages.  
  
After fixing all selinux alerts.  
Check services.  
```  
systemctl enable --now mariadb   
systemctl status mariadb  
systemctl enable --now nginx  
systemctl status nginx  
systemctl enable --now php-fpm  
systemctl status php-fpm  
systemctl enable --now postfix  
systemctl status  postfix  
systemctl enable --now dovecot  
systemctl status dovecot  
```  
#### 9.2.4 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# passage selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  
