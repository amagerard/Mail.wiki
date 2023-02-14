[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|3- Dovecot|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
# 3. Dovecot.  
  
## 3.1 Deuxième partie.  
Dovecot est le server IMAP.  
Il permet de recevoir les messages.  
Les ports utilisés sont: 143(TLS) , 993 (SSL).  
  
## 3.2  Créer les certificats.  
J'ai besoin de :  
/etc/ssl/certs/hermes.crt (à créer).  
/etc/ssl/certs/CA.crt  (existe déjà).  
/etc/ssl/private/hermes.key (à créer).  
Suivre la procédure [Certificats](../../TemplateVM/wiki/Certificats)  
Chapitre 6.3.1  
  
## 3.3 Configuration postfix pour SSL.  
`vi /etc/postfix/main.cf`  
```  
#smtpd_tls_cert_file = /etc/pki/tls/certs/postfix.pem  
smtpd_tls_cert_file = /etc/ssl/certs/hermes.crt  
#smtpd_tls_key_file = /etc/pki/tls/private/postfix.key  
smtpd_tls_key_file = /etc/ssl/private/hermes.key  
#smtp_tls_CApath = /etc/pki/tls/certs  
smtp_tls_CApath = /etc/ssl/certs  
#smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt  
smtp_tls_CAfile = /etc/ssl/certs/CA.crt  
```  
## 3.4 Activer le service de soumission de Postfix.  
Les client de messagerie pourront soumettre des e-mails au serveur SMTP Postfix.  
`vi /etc/postfix/master.cf`  
```vim  
submission inet n       -       n       -       -       smtpd  
  -o syslog_name=postfix/submission  
  -o smtpd_tls_security_level=encrypt  
  -o smtpd_tls_wrappermode=no  
  -o smtpd_sasl_auth_enable=yes  
#  -o smtpd_tls_auth_only=yes  
#  -o smtpd_reject_unlisted_recipient=no  
#  -o smtpd_client_restrictions=$mua_client_restrictions  
#  -o smtpd_helo_restrictions=$mua_helo_restrictions  
#  -o smtpd_sender_restrictions=$mua_sender_restrictions  
   -o smtpd_relay_restrictions=permit_sasl_authenticated,reject  
   -o smtpd_recipient_restrictions=permit_mynetworks,permit_sasl_authenticated,reject  
   -o smtpd_sasl_type=dovecot  
   -o smtpd_sasl_path=private/auth  
#  -o milter_macro_daemon_name=ORIGINATING  
smtps     inet  n       -       n       -       -       smtpd  
  -o syslog_name=postfix/smtps  
  -o smtpd_tls_wrappermode=yes  
  -o smtpd_sasl_auth_enable=yes  
#  -o smtpd_reject_unlisted_recipient=no  
#  -o smtpd_client_restrictions=$mua_client_restrictions  
#  -o smtpd_helo_restrictions=$mua_helo_restrictions  
#  -o smtpd_sender_restrictions=$mua_sender_restrictions  
#  -o smtpd_recipient_restrictions=  
   -o smtpd_relay_restrictions=permit_sasl_authenticated,reject  
   -o smtpd_recipient_restrictions=permit_mynetworks,permit_sasl_authenticated,reject  
   -o smtpd_sasl_type=dovecot  
   -o smtpd_sasl_path=private/auth  
#  -o milter_macro_daemon_name=ORIGINATING  
```  
Versions ssl et tls supportées.  
`openssl ciphers -v | awk '{print $2}' | sort | uniq`  
```  
SSLv3  
TLSv1  
TLSv1.2  
TLSv1.3  
```  
`vi /etc/postfix/main.cf`  
Ajouter à la fin du fichier.  
```vim  
#Force TLSv1.3  
smtpd_tls_mandatory_protocols = !SSLv3, !TLSv1.3  
smtp_tls_mandatory_protocols  = !SSLv3, !TLSv1.3  
smtpd_tls_protocols           = !SSLv3, !TLSv1.3  
smtp_tls_protocols            = !SSLv3, !TLSv1.3  
```  
`systemctl restart postfix`  
Vérification  des ports 25,465 et 587.  
`ss -lnpt | grep master`  
```vim  
LISTEN 0   100    0.0.0.0:587     0.0.0.0:*   users:(("master",pid=3203,fd=17))  
LISTEN 0   100    0.0.0.0:465     0.0.0.0:*   users:(("master",pid=3393,fd=20))  
LISTEN 0   100    0.0.0.0:25      0.0.0.0:*   users:(("master",pid=3203,fd=13))  
```  
## 3.5  Dovecot  
### 3.5.1 Installation.  
`dnf install dovecot`  
`vi /etc/dovecot/dovecot.conf`  
```vim  
# Protocols we want to be serving.  
#protocols = imap pop3 lmtp submission  
protocols = imap pop3 lmtp  
# desactivation Ipv6  
#listen = *, ::  
listen = *  
```  
`systemctl enable --now dovecot`  
  
### 3.5.2 Chemin du dossier mail.  
`postconf mail_spool_directory`  
```  
mail_spool_directory = /var/mail  
```  
  
##  3.5.3 Configuration.  
  
Bien suivre ce qui suit...  
  
`vi /etc/dovecot/conf.d/10-mail.conf`  
```  
mail_location = maildir:~/Maildir  
mail_privileged_group = mail  
```  
Ajouter dovecot au groupe mail.  
`gpasswd -a dovecot mail`  
  
Modifiez la définition du service LMTP.  
`vi /etc/dovecot/conf.d/10-master.conf`  
```vim  
service lmtp {  
 unix_listener /var/spool/postfix/private/dovecot-lmtp {  
   mode = 0600  
   user = postfix  
   group = postfix  
  }  
}  
```  
`vi /etc/postfix/main.cf`  
```vim  
#mailbox_transport = lmtp:unix:/var/lib/imap/socket/lmtp  
mailbox_transport = lmtp:unix:private/dovecot-lmtp  
# mettre à la fin du fichier  
smtputf8_enable = no  
```  
`vi /etc/dovecot/conf.d/10-auth.conf`  
```  
#disable_plaintext_auth = yes  
disable_plaintext_auth = yes  
#auth_username_format = %Lu  
auth_username_format = %n  
#auth_mechanisms = plain  
auth_mechanisms = plain login  
```  
SASL Authentication Between Postfix and Dovecot.  
`vi /etc/dovecot/conf.d/10-master.conf`  
```vim  
# Postfix smtp-auth  
  #unix_listener /var/spool/postfix/private/auth {  
  #  mode = 0666  
  #}  
    unix_listener  /var/spool/postfix/private/auth  {  
    mode = 0600  
    user = postfix  
    group = postfix  
    }  
  # Auth process is run as this user.  
  #user = $default_internal_user  
}  
```  
Création automatique de la  poubelle.  
`vi /etc/dovecot/conf.d/15-mailboxes.conf`  
  
Pour créer automatiquement un dossier, ajoutez simplement la ligne suivante dans la section de la boîte aux lettres.  
auto = create  
Exemple :  
```vim  
mailbox Trash {  
       auto = create  
       special_use = \Trash  
  }  
```  
Configuration du cryptage SSL / TLS.  
`vi /etc/dovecot/conf.d/10-ssl.conf`  
```vim  
ssl = required  
#ssl_cert = </etc/pki/dovecot/certs/dovecot.pem  
#ssl_key = </etc/pki/dovecot/private/dovecot.pem  
ssl_cert = </etc/pki/tls/certs/hermes.crt  
ssl_key = </etc/pki/tls/private/hermes.key  
ssl_ca = </etc/pki/tls/certs/CA.crt  
ssl_dh = </etc/dovecot/dh.pem  
ssl_min_protocol = TLSv1.2  
ssl_cipher_list = PROFILE=SYSTEM  
#ssl_prefer_server_ciphers = no  
ssl_prefer_server_ciphers = yes  
```  
Générer le paramètre diffie-hellman.  
`openssl dhparam -out /etc/dovecot/dh.pem 4096`  
La génération de ce fichier prend plus de 15 minutes.  
  
Redemarrage de postfix et dovecot.  
`systemctl restart postfix`  
`systemctl restart dovecot`  
  
## 3.5.4  Test de la messagerie avec thunderbird.  
Ce test necessite l'installation de gnome-shell.  
voir [Gnome-shell](../../TemplateVM/wiki/Gnome-shell)  
Créer 2 comptes locaux sur le serveur.  
Nom: `<Username>`  
Adresse mail : `username@ol26modk.com`  
Password : `<votre password>`  
Accepter le certificat pour IMAP et SMTP.  
Remarque : La première connexion au SMTP necessite une deuxième connexion.  
Faire plusieurs  tests  avec les 2 comptes locaux.  
IMAP 143 TLS , 993 SSL  
SMTP 587 TLS , 465 SSL  
  
  
  
  
  
  
  
  
  
