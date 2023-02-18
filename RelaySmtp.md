[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|7- RelaySmtp|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
# 7. Relay-smtp.  
Mon serveur de messagerie n'est pas connu de l 'internet.  
C'est pour envoyer des mails vers l 'extérieur.  
## 7.1 Pré-requis :  
- Provider qui n’impose pas  la double identification.  
- Port smtp : 587 TLS  
- Avoir un compte de messagerie ( login, mot de passe)  
- Certificats auto-signé.  
## 7.2 Configuration.  
`vi  /etc/postfix/main.cf`  
Bien faire attention si une ligne existe déjà.  
```  
# certificats auto signés non émis par une Autorité de Certification  
smtpd_tls_cert_file = /etc/ssl/certs/hermes.crt  
smtpd_tls_key_file = /etc/ssl/private/hermes.key  
smtpd_tls_CApath = /etc/ssl/certs  
smtpd_tls_CAfile = /etc/ssl/certs/CA.crt  
```  
`vi /etc/postfix/main.cf`  
A ajouter à la fin de votre fichier.  
  
```  
relayhost = [smpt.provider.com]:587  
smtp_use_tls = yes  
smtp_tls_security_level = may  
smtp_sasl_auth_enable = yes  
smtp_sasl_security_options = noanonymous  
header_size_limit = 409600  
smtp_generic_maps = hash:/etc/postfix/generic_host  
smtp_sasl_password_maps = hash:/etc/postfix/smarthost_passwd  
```  
  
`vi /etc/postfix/smarthost_passwd`  
```  
 [smpt.provider.com]:587   login@domain-provider:<password>  
 # exemple : [smtp.googl.com]:587   jean.benoit@googl.com:67jkipkBHJnFTT  
```  
`vi /etc/postfix/generic_host`  
```  
@<votre domaine>   <votre-adresse-mail-provider>@<domaine-provider>  
# exemple: @ol26modk.com    jean.benoit@googl.com  
```  
Créer un fichier generic_host.db  
`postmap generic_host`  
Créer un fichier smarthost_passwd.db  
`postmap smarthost_passwd`  
  
`chmod 650 /etc/postfix/smarthost_passwd.db`  
`chmod 650 /etc/postfix/generic_host.db`  
  
`systemctl restart postfix`  
  
`rm /etc/postfix/smarthost_passwd`  
`rm /etc/postfix/generic_host`  
## 7.3 Test.  
A partir d'un compte mail que vous avez créé.  
Envoyer un mail à destination d'une adresse mail d'un autre domaine  
connu de l 'internet.  
