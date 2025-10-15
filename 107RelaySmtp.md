[HOME](../../TemplateVM/wiki/home)  
### Redhat10/Mail  
|[1- Network](./101Network)|[2- Postfix](./102Postfix)|[3- Dovecot](./103Dovecot)|[4- Postfixadmin](./104Postfixadmin)|[5- PostfixMariaDB](./105PostfixMariaDB)|[6- DovecotMariaDB](./106DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|7- RelaySmtp|[8- Troubleshoot](./108Troubleshooting)| [9- Selinux](./109Selinux)|[10- GnomeShell](./100GnomeShell)|[11- Maintenance](./110Maintenance)| |  
  
# 7. Relay-smtp.  
The mail server is not known to the internet.  
It is to send emails to the outside.  
  
__Warnings__ :  
  
The Redhat 10 Postfix version offers lmdb by default instead of hash to generate the smarthost_passwd and generic_host  lmdb  files.  
The problem  it is possible to read the password with the more command from the lmdb files.  
For now, and based on the forums, I haven't found any solutions.  
  
## 7.1 Prerequisites.  
- Provider which does not impose double identification.  
- Port smtp : 587 TLS.  
- Have an email account (login, password).  
- Self-signed certificates.  
## 7.2 Configuration.  
  
`vi  /etc/postfix/main.cf`  
Be careful if a line already exists.  
```  
# auto certificates signed not issued by a certification authority  
smtpd_tls_cert_file = /etc/ssl/certs/hermes-ecc.crt  
smtpd_tls_key_file = /etc/ssl/private/hermes-ecc.key  
smtp_tls_CApath = /etc/ssl/certs  
smtp tls_CAfile = /etc/ssl/certs/CA-ecc.crt  
```  
`vi /etc/postfix/main.cf`  
To be added at the end of your file.  
  
```  
relayhost = [smtp.provider.com]:587  
smtp_use_tls = yes  
smtp_tls_security_level = may  
smtp_sasl_auth_enable = yes  
smtp_sasl_security_options = noanonymous  
header_size_limit = 409600  
smtp_generic_maps = lmdb:/etc/postfix/generic_host  
smtp_sasl_password_maps = lmdb:/etc/postfix/smarthost_passwd  
```  
  
`vi /etc/postfix/smarthost_passwd`  
```  
 [smtp.provider.com]:587   < your account from provider>:<password>  
 # example : [smtp.googl.com]:587   jean.benoit@googl.com:67jkipkBHJnFTT  
```  
`vi /etc/postfix/generic_host`  
```  
@<your domain>   <your email from provider>  
# example: @ol26modk.com    jean.benoit@googl.com  
```  
Create generic_host.db file.  
`postmap /etc/postfix/generic_host`  
Create smarthost_passwd.db file.  
`postmap /etc/postfix/smarthost_passwd`  
  
`chmod 650 /etc/postfix/smarthost_passwd.lmdb`  
`chmod 650 /etc/postfix/generic_host.lmdb`  
  
`systemctl restart postfix`  
  
`rm /etc/postfix/smarthost_passwd`  
`rm /etc/postfix/generic_host`  
## 7.3 Test.  
From an email account that you have created.  
Send an e-mail to an e-mail address from another domain  
known to the Internet.  
  
Please reinstall  cyrus-sasl-plain  if you uninstall gnome (not always true).  
  
  
  
  
  
