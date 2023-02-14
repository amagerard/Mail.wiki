[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|1- Reseau|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
  
  
  
  
  
# 1. Reseau  
## 1.1 Prérequis.  
Le serveur de messagerie est un clone du TemplateVM.  
Voir [installation TemplateVM](../../TemplateVM/wiki/installation).  
Vous avez besoin d'un serveur DNS.  
Voir [Installation-DNS](/PowerDNS/wiki/reseau).  
Le tuto est sur la base de cet exemple.  
Serveur DNS : 192.168.90.41  
Nom du serveur dns : dns1.ol26modk.com  
Domaine : ol26modk.com  
IP du serveur de messagerie  : 192.168.60.41  
Nom du serveur de messagerie: hermes.ol26modk.com  
Alias :  
smtp.ol26modk.com| CNAME|hermes.ol26modk.com|  
|:---|:---|:---|  
|imap.ol26modk.com|CNAME| hermes.ol26modk.com|  
|mail.ol26modk.com|CNAME|hermes.ol26modk.com|  
|ol26modk.com     |MX|hermes.ol26modk.com|  
Un compte de messagerie externe pour le relay.  
  
Le status de selinux est 'permissive'.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
Important: ne pas créer de compte mail de "production" avec selinux avec le statut "permissive".  
Ce sera uniquement des comptes mail de test que nous suprimerons avant d'activer selinux en enforcing.  
  
  
Les 2 subnets `192.168.90.0/24` et `192.168.60.0/24`  
ont été créés par pfsense.  
Si vous êtes un apprenti, vous pouvez mettre dans le même subnet les servers dns  et de messagerie.  
  
Désinstaller rmstp (si installé).  
`dnf remove msmtp`  
  
  
## 1.2 Configuration reseau  
Ip : 192.168.60.41/24  
Gateway: 192.168.60.254  
Domaine: ol26modk.com  
Nom serveur: hermes.ol26modk.com  
  
  
`vi /etc/hostname`  
```
hermes  
```
Au prompt vous aurez : `<username>@hermes`    
  
Ce fichier est consulté avant l ‘accès à l ‘internet.  
`vi /etc/hosts`  
```vim  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.41  hermes.ol26modk.com   mail.ol26modk.com hermes  
```  
`vi /etc/sysconfig/network`  
```vim  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=hermes.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Mettre un «# » devant la ligne pour désactiver le dhcp et  
supprimer les « # » pour l’IP statique.  
```  
# config ethernet card -------  
NAME=eth0  
DEVICE=eth0  
HWADDR="00:0C:29:F7:26:15"  
ONBOOT="yes  
#  
### mode dhcp ------  
#BOOTPROTO="dhcp"  
#  
### mode static -------  
BOOTPROTO="none"  
IPADDR=192.168.60.41  
# prefix CIDR as netmask  
PREFIX=24  
GATEWAY=192.168.60.254  
#  
###  DNS  
DNS1=192.168.90.41  
#DNS2=  
DOMAIN="ol26modk.com"  
```  
Ne pas oublier de modifier l’adresse mac de la carte réseau.  
Réinitialiser la carte reseau.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  

Mise à jour :  
`dnf  update`  
## 1.3 Pare-feu  
  Reprendre les règles du Parefeu de TemplateVM.  
  voir [Configuration du pare-feu](/TemplateVM/wiki/pare-feu)  
  Ajouter les règles.  
  ```  
  ufw allow 'SMTP TLS'  
  ufw allow 'SMTP SSL'  
  ufw allow 'IMAP TLS'  
  ufw allow 'IMAP SSL'  
  ufw allow 'WWW Full'  
  ufw allow OUT 'SMTP TLS'  
  ufw allow OUT 'SMTP SSL'  
  ufw allow OUT 'IMAP TLS'  
  ufw allow OUT 'IMAP SSL'  
  ufw allow OUT 'WWW Full'  
  ```  
 `ufw status verbose`  
```vim  
 Status: active  
Logging: on (medium)  
Default: deny (incoming), deny (outgoing), disabled (routed)  
New profiles: skip  
  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.14.0/29  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
587/tcp (SMTP TLS)         ALLOW IN    Anywhere  
465/tcp (SMTP SSL)         ALLOW IN    Anywher   
993/tcp (IMAP SSL)         ALLOW IN    Anywher   
143/tcp (IMAP TLS)         ALLOW IN    Anywher   
  
123/udp (NTP2)             ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
```  
  
  
  
  
  
  
