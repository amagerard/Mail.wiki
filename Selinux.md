[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|[4- Postfixadmin](./postfixadmin)|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| 9- Selinux|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
  
# 9. Selinux  
  
Voir [TemplateVM/selinux](../../TemplateVM/wiki/selinux). Chapitre 4.2  
  
## 9.1 Activer selinux.  
`vi /etc/crontab`  
```  
#@reboot root setenforce 0  
```  
Supprimer tous les comptes virtuels de  test créés par Postfixadmin.  
Supprimer les dossiers de ces comptes.  
cd `/var/vmail/ol26modk.com`  
ol26modk.com est le domaine de cet exemple.  
  
Arrêt des services au demarrage.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable postfix`  
`systemctl disable dovecot`  
  
Vérifier que setroubleshoot est bien present.  
`rpm -qa| grep setroubleshoot`  
Si pas présent, il faudra l'installer.  
`dnf install setroubleshoot`  
Redémarrer la machine.  
`reboot` ou `init 6`  
  
## 9.2 Correction des alertes.  
  
Ouvrir une console  en root.  
`journalctl -f`  
  
Ouvrir une autre console en root.  
  
1-Démarrer un par un chaque service et visualiser ce qu'affiche `journalctl -f`.  
Le journal affiche les erreurs selinux et propose une ou des solutions.  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Redemarrer autant de fois le service jusqu'à ne plus avoir de messages d'alerte selinux.  
  
2- Aller sur l 'interface web de  postfixadmin pour ouvrir une session.  
Visualiser le journal qui affichera les erreurs selinux et vous proposera une solution.  
  
3-Créer un compte mail avec postfixadmin.  
Vous aurez un message d'alerte de selinux avec la proposition de faire :  
setsebool -P domain_can_mmap_files 1  
Recommencer  l'opération suppression du compte et création du compte mail jusqu'à ne plus avoir de messages d'alerte selinux.  
  
Vérifier les services.  
```  
systemctl enable --now mariadb   
systemctl status mariadb  
systemctl enable --now httpd  
systemctl status httpd  
systemctl enable --now postfix  
systemctl status  postfix  
systemctl enable --now dovecot  
systemctl status dovecot  
```  
Pour terminer, redemarrer votre serveur.  
`reboot` ou `init 6`  
