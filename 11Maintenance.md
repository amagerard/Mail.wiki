[HOME](../../TemplateVM/wiki/home)  
### RedHat/Mail  
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| [9- Selinux](./09Selinux)|[10- GnomeShell](./10GnomeShell)|11- Maintenance| |  
  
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
