[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|11-Sauvegarde|  
# 11. Sauvegarde.  
  
## 11.1 Sauvegarder la base posfixadmin.  
`mysqldump -u root -p postfixadmin > backup_postfixadmin.sql`  
## 11.2 Restaurer la base postfixadmin.  
`mysql -u root -p postfixadmin < backup_postfixadmin.sql`  
  
## 11.3 Dossier des comptes virtuels.  
`cd /var/vmail/<domaine>.`  
