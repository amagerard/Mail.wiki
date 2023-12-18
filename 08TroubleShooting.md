  
  
[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/Mail   
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|8- Troubleshoot| [9- Selinux](./09Selinux)|[10- GnomeShell](./10GnomeShell)|[11- Backup](./11Backup)||  
  
# 8. Troubleshooting.  
## 8.2 Service Postfix.  
`systemctl status postfix`  
The postfix service status displays this message.  
`restorecon[4541]: /usr/sbin/restorecon: lstat(/var/spool/postfix/pid/master.pid) failed: No such file or director`    
The solution to remove this message.  
`systemctl stop postfix`  
`systemctl disable postfix`  
`vi /usr/lib/systemd/system/postfix.service`  
Add a line.  
```  
ExecStartPre=-/usr/bin/touch /var/spool/postfix/pid/master.pid  
```  
Before the line below.  
```  
ExecStartPre=-/usr/sbin/restorecon -R /var/spool/postfix/pid/master.pid  
```  
`systemctl enable --now postfix`  
`systemctl status postfix`  
`reboot` and recheck postfix status.  
  
## 8.3 Automatic restart.  
If for some reason the dovecot or postfix services would be stopped.  
  
### 8.3.3 dovecot.  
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
  
  
### 8.3.4 Postfix.  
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
### 8.2.5 Command list.  
Purge all queues.  
`postsuper -d ALL`  
Queues list.  
` postqueue -p`  
