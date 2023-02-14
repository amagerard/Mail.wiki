[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|6- DovecotMariaDB|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
# 6. Dovecot-MariaDB  
  
## 6.1 Troisième partie (3/3).  
  
Configurer Dovecot  pour utiliser la base de données MySQL / MARIADB.  
  
  
## 6.2 Installation.  
`dnf install -y dovecot-mysql`  
## 6.3 Configuration.  
`vi /etc/dovecot/conf.d/10-mail.conf`  
```vim  
mail_location = maildir:~/Maildir  
mail_home = /var/vmail/%d/%n  
```  
`vi /etc/dovecot/conf.d/10-auth.conf`  
```  
auth_username_format = %u  
!include auth-sql.conf.ext  
#!include auth-system.conf.ext  
auth_debug = yes  
auth_debug_passwords = yes  
```  
`vi /etc/dovecot/dovecot-sql.conf.ext`  
```vim  
driver = mysql  
connect = host=localhost dbname=postfixadmin user=postfixadmin password=D51mbt49!  
#  
default_pass_scheme = BLF-CRYPT  
#  
password_query = SELECT username AS user,password FROM mailbox WHERE username = '%u' AND active='1'  
#  
user_query = SELECT maildir, 2000 AS uid, 2000 AS gid FROM mailbox WHERE username = '%u' AND active='1'  
#  
iterate_query = SELECT username AS user FROM mailbox  
```  
`systemctl restart dovecot`  
  
## 6.4 Test  
Créer 2 comptes  mails à partir de postfixadmin.  
Utiliser Thunderbird et ajouter les 2 comptes mails.  
Envoyer et recevoir des messages entre les 2 comptes mails.  
IMAP 143 TLS , 993 SSL  
SMTP 587 TLS , 465 SSL  
  
