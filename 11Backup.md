  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| [9- Selinux](./09Selinux)|[10- GnomeShell](./10GnomeShell)|11- Backup| |   
  
# 11. Backup.  
  
## 11.1 Save the posfixadmin database.  
`mariadb-dump -u root -p postfixadmin > backup_postfixadmin.sql`  
## 11.2 Restore the postfixadmin database.  
`mariadb -u root -p postfixadmin < backup_postfixadmin.sql`  
  
## 11.3 Virtual accounts folder.  
`cd /var/vmail/<domain>`.  
