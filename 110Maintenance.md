
[HOME](../../TemplateVM/wiki/home)  
### RedHat10/Mail  
|[1- Network](./101Network)|[2- Postfix](./102Postfix)|[3- Dovecot](./103Dovecot)|[4- Postfixadmin](./104Postfixadmin)|[5- PostfixMariaDB](./105PostfixMariaDB)|[6- DovecotMariaDB](./106DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./107RelaySmtp)|[8- Troubleshoot](./108Troubleshooting)| [9- Selinux](./109Selinux)|[10- GnomeShell](./100GnomeShell)|11- Maintenance| |  
  
  
# 11. Maintenance.  
  
 ## 11.1 Database.  
  
 Save the postfixadmin database.  
`mariadb-dump -u root  -p postfixadmin   > backup_postfixadmin.sql`  
  
Save only data.  
`mariadb-dump -u root -p  --no-create-db --no-create-info postfixadmin  > backup_postfixadmin_data.sql`  
  
Restore the postfixadmin database.  
`mariadb -u root -p postfixadmin < backup_postfixadmin.sql`  
  
Restore only date.  
`mariadb -u root -p postfixadmin < backup_postfixadmin_data.sql`  
  
Change password.  
`mariadb -u root -p mysql`  
`MariaDB [mysql]> select user,host,password from mysql.user;`  
`alter user 'username'@'localhost' identified by 'NewPassword';`  
  
  
## 11.2 Virtual accounts folder.  
`cd /var/vmail/<domain>`.  
  
## 11.3 Automatic restart.  
If for some reason the dovecot or postfix services would be stopped.  
  
### 11.3.1 dovecot.  
`mkdir -p /etc/systemd/system/dovecot.service.d`  
`vi /etc/systemd/system/dovecot.service.d/custom.conf`  
```vim  
#linuxbabe  Xiao Guoan  
[Service]  
Restart=always  
RestartSec=5s  
```  
`systemctl daemon-reload`  
test: `pkill dovecot`  
wait 5 s.  
`systemctl status dovecot`  
  
  
### 11.3.2 Postfix.  
`mkdir -p /etc/systemd/system/postfix.service.d`  
`vi /etc/systemd/system/postfix.service.d/custom.conf`  
```vim  
#linuxbabe  Xiao Guoan  
[Service]  
Restart=on-failure  
RestartSec=5s  
```  
`systemctl daemon-reload`  
test: `pkill master`  
wait 5 s.  
`systemctl status postfix`  
### 11.4 Command list.  
- Purge all queues.  
`postsuper -d ALL`  
- Queues list.  
` postqueue -p`  
- Mail Server : Mail Log Report : pflogsumm.  
`dnf -y install postfix-perl-scripts`  
 Generate mail log summary for yesterday.  
`perl /usr/sbin/pflogsumm -d yesterday /var/log/maillog`  
