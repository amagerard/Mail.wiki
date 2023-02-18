[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|5- PostfixMariaDB|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
# 5. Postfix-MariaDB.  
## 5.1 Troisième partie (2/3).  
Configurer Postfix pour utiliser la base de données MySQL / MARIADB  
## 5.2 Installation.  
`dnf install -y postfix-mysql`  
## 5.3 Configuration.  
`vi  /etc/postfix/main.cf`  
Mettre ce qui suit à la fin du fichier.  
```  
virtual_mailbox_domains = proxy:mysql:/etc/postfix/sql/mysql_virtual_domains_maps.cf  
virtual_mailbox_maps =  
   proxy:mysql:/etc/postfix/sql/mysql_virtual_mailbox_maps.cf,  
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf  
virtual_alias_maps =  
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_maps.cf,  
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf,  
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf  
       
virtual_transport = lmtp:unix:private/dovecot-lmtp  
```  
Créer le répertoire "sql".  
`mkdir /etc/postfix/sql/`  
Créer les fichiers suivants.  
`vi /etc/postfix/sql/mysql_virtual_domains_maps.cf`  
```vim  
user = postfixadmin  
password = D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT domain FROM domain WHERE domain='%s' AND active = '1'  
#query = SELECT domain FROM domain WHERE domain='%s'  
#optional query to use when relaying for backup MX  
#query = SELECT domain FROM domain WHERE domain='%s' AND backupmx = '0' AND active = '1'  
#expansion_limit = 100  
```  
`vi /etc/postfix/sql/mysql_virtual_mailbox_maps.cf`  
```vim  
user = postfixadmin  
password =  D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT maildir FROM mailbox WHERE username='%s' AND active = '1'  
#expansion_limit = 100  
```  
`vi /etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf`  
```vim  
user = postfixadmin  
password = D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT maildir FROM mailbox,alias_domain WHERE alias_domain.alias_domain = '%d' and mailbox.username = CONCAT('%u', '@', alias_domain.target_domain) AND mailbox.active = 1 AND alias_domain.active='1'  
```  
`vi /etc/postfix/sql/mysql_virtual_alias_maps.cf`  
```vim  
user = postfixadmin  
password = D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT goto FROM alias WHERE address='%s' AND active = '1'  
#expansion_limit = 100  
```  
`vi /etc/postfix/sql/mysql_virtual_alias_domain_maps.cf`  
```vim  
user = postfixadmin  
password = D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('%u', '@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'  
```  
`vi /etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf`  
```vim  
# handles catch-all settings of target-domain  
user = postfixadmin  
password = D51mAB49!  
hosts = localhost  
dbname = postfixadmin  
query = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'  
```  
Autoriser en  lecture seulement pour root et postfix.  
`chmod 0640 /etc/postfix/sql/*`  
`setfacl -R -m u:postfix:rx /etc/postfix/sql/`  
  
Utilisation uniquement des comptes virtuels et pas locaux.  
`vi /etc/postfix/main.cf`  
Modifier la ligne mydestination.  
```vim  
# See also below, section "REJECTING MAIL FOR UNKNOWN LOCAL USERS".  
#  
mydestination =  $myhostname, localhost.$mydomain, localhost  
```  
Et ajouter à la fin du fichier.  
`vi /etc/postfix/main.cf`  
```vim  
virtual_mailbox_base = /var/vmail  
virtual_minimum_uid = 2000  
virtual_uid_maps = static:2000  
virtual_gid_maps = static:2000  
```  
`systemctl restart postfix`  
## 5.4 Créer un utilisateur vmail sans home.  
Par défaut les UID users et les GID group sont limités à 999.  
`vi /etc/login.defs`  
Modifier les lignes.  
```vim  
SYS_UID_MAX            2001  
SYS_GID_MAX            2001  
```  
`adduser vmail --system --uid 2000 --user-group --no-create-home`  
`cat /etc/passwd| grep vmail`  
```vim  
vmail:x:2000:2000::/home/vmail:/bin/bash  
```  
`mkdir /var/vmail/`  
`chown -R vmail:vmail /var/vmail/`  
  
  
  
