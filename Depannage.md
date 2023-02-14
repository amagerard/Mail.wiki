[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/Mail   
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|8- Depannage| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|   
# 8. Dépannage.  
## 8.1 Service Postfix.  
Le statut du service postfix affiche  ce message (code=exited, status=255/EXCEPTION).  
`systemctl status postfix`  
La solution pour supprimer ce message (code=exited, status=255/EXCEPTION).  
`systemctl stop postfix`  
`systemctl disable postfix`  
`vi /usr/lib/systemd/system/postfix.service`  
Rajouter une ligne  
```vim  
ExecStartPre=-/usr/bin/touch /var/spool/postfix/pid/master.pid  
```  
avant la ligne ci-dessous.  
```  
ExecStartPre=-/usr/sbin/restorecon -R /var/spool/postfix/pid/master.pid  
```  
`systemctl enable --now postfix`  
`systemctl status postfix`  
`reboot` et réverifier le statut de postfix.  
  
## 8.2 Redémarrage automatique.  
Si pour une raison les services dovecot ou postfix seraient arrêtés.  
  
### 8.2.3 dovecot.  
`mkdir -p /etc/systemd/system/dovecot.service.d/`  
`vi /etc/systemd/system/dovecot.service.d/custom.conf`  
```vim  
#linuxbabe  Xiao Guoan  
[Service]  
Restart=always  
RestartSec=5s  
```  
`systemctl daemon-reload`  
test: `pkill dovecot`  
wait 5 s  
`systemctl status dovecot`  
  
  
### 8.2.4 Postfix.  
`mkdir -p /etc/systemd/system/postfix.service.d/`  
`vi /etc/systemd/system/postfix.service.d/custom.conf`  
```vim  
#linuxbabe  Xiao Guoan  
[Service]  
Restart=on-failure  
RestartSec=5s  
```  
`systemctl daemon-reload`  
test: `pkill master`  
wait 5 s  
`systemctl status postfix`  
  
  
  
  
  
  
