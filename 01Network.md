  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|1- Network|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|[4- Postfixadmin](./04Postfixadmin)|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| [9- Selinux](./09Selinux)|[10- GnomeShell](./10GnomeShell)|[11- Backup](./11Backup)||  
  
  
# 1. Network.  
## 1.1 Prerequisites.  
The mail server is a TemplateVM clone. See [installation TemplateVM](../../TemplateVM/wiki/01Installation).  
You need a dns server. See [dns installation](../../PowerDNS/wiki/02Network).  
This tutorial is with Gnome shell already installed.  
``` 
The last verification of this tutorial dates from April 15, 2023. 
The installation was a success. 
```  

  
The status of selinux is `permissive`.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
  
The 2 subnets were created by pfsense.  
DNS:&nbsp;&nbsp;  `192.168.90.0/24`   
SRV:&nbsp;&nbsp;  `192.168.60.0/24`  
If you are an apprentice, you can put all the servers in the same subnet.   


This procedure is based on this example.  
DNS Server IP : `192.168.90.41`  
DNS Server Name: `dns1.ol26modk.com`  
Domain : `ol26modk.com`  
Mail Server IP  : `192.168.60.41`  
Mail Server Name: `hermes.ol26modk.com`  
|`smtp.ol26modk.com`| CNAME|`hermes.ol26modk.com`|  
|:---|:---|:---|  
|`imap.ol26modk.com`|CNAME| `hermes.ol26modk.com`|  
|`mail.ol26modk.com`|CNAME|`hermes.ol26modk.com`|  
|`ol26modk.com`     |MX|`hermes.ol26modk.com`|  
  
An external email account for the relay.  
Mail adress: `jean.benoit@googl.com`.  
Account: `jean.benoit@googl.com`.  
Provider: `googl.com`.  
SMTP Provider:`smtp.googl.com`.  

This tutorial from April 23, 2023 allows you to no longer delete accounts with the passage selinux in enforcing.  
  
Important: do not create a "production" email account with selinux "permissive" status.  
It will only be test email accounts that we will delete before activating selinux in "enforcing".  
    

    
Uninstall rmstp (if installed).  
`dnf remove msmtp`  
  
  
## 1.2  Network configuration.  
Mail server ip: `192.168.60.41`  
Gateway: `192.168.60.254`  
Domain: `ol26modk.com`  
Nom serveur: `hermes.ol26modk.com`  
  
  
`vi /etc/hostname`  
```  
hermes  
```  
At the prompt you will have: `<username>@hermes`  
  
This file is consulted before Internet access.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.41  hermes.ol26modk.com   mail.ol26modk.com hermes  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=hermes.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Put a “#” in front of the line to deactivate the dhcp and  
remove the “#” for the static IP.  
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
Do not forget to change the mac address of the network card.  
Reset the network card.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
Update :  
`dnf  update`  
## 1.3 Firewall.  
Take over the rules of the TemplateVM firewall.  
See [Firewall configuration](../../TemplateVM/wiki/03Firewall)  
Add rules.  
  ```  
  ufw allow 'SMTP TLS'  
  ufw allow 'SMTP SSL'  
  ufw allow 'IMAP TLS'  
  ufw allow 'IMAP SSL'  
  ufw allow 'WWW Full'  
  Maybe already done.
  ufw allow OUT 'SMTP TLS'  
  ufw allow OUT 'SMTP SSL'  
  ufw allow OUT 'IMAP TLS'  
  ufw allow OUT 'IMAP SSL'  
  ufw allow OUT 'WWW Full'  
  ```  
 `ufw status verbose`  
```  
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
25/tcp (SMTP)              ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
```  
Restart mail server.  
`reboot` or `init6`  

