[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|2- Postfix|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
  
# 2. Installation postfix avec des comptes locaux.  
## 2.1 Première partie  
Postfix est le serveur smtp.  
Il permet d'envoyer des messages.  
Les ports smtp  sont:  
25 (pas de chiffrement), 587 (TLS), 465 (SSL).  
La procédure reprend l'installation d'un serveur de messagerie de Xiao Guoan.  
Source : https://www.linuxbabe.com/mail-server/postfixadmin-ubuntu  
Xiao Guoan donne  des informations plus détaillées.  
Il est IMPORTANT de suivre l'ordre d'installation.  
- Première partie: envoyer des messages à destination de comptes locaux.  
SSL non activé.  
- Deuxième partie: envoyer et recevoir des messages à partir d'un comptes locaux.  
SSl activé.  
- Troisième partie: envoyer et recevoir des messages à partir de MariaDB. Les comptes locaux  
sont désactivés. SSL est activé.  
  
## 2.2 Postfix.  
`dnf install postfix  s-nail`  
J'ai désactivé l ' Ipv6  
`vi /etc/postfix/main.cf`  
```vim  
# Enable IPv4, and IPv6 if supported  
inet_protocols = ipv4  
```  
`systemctl enable --now postfix`  
  
test de messagerie  
echo "test mail" |mail -s  "COUCOU ME VOILOU"  `<username>`  
mail --> vous avez un mail  
ls -l /var/mail -> vous devez voir voir dossier `<username>`  
more `/var/mail/<username>`  
  
  
## 2.3 Configuration de postfix.  
Dossier ou sont les mails.  
`postconf mail_spool_directory`  
```  
mail_spool_directory = /var/mail  
```  
Changer les paramètres pour postfix.  
`vi /etc/postfix/main.cf`  
et remettre à l 'endroit exact où sont déclarés ces variables.  
```  
inet_interfaces = all  
myhostname = mail.ol26modk.com  
mydomain = ol26modk.com  
myorigin = ol26modk.com  
mydestination = ol26modk.com,$myhostname, localhost.$mydomain, localhost  
```  
`systemctl restart postfix`  
  
## 2.4 Test de messagerie  
echo "test mail" |mail -s  "COUCOU ME REVOILOU"  <username>@ol26.modk.com  
mail --> vous avez un mail.  
ls -l /var/mail -> vous devez voir voir dossier `<username>`.  
more `/var/mail/<username>`  
