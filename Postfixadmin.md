[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Reseau](./reseau)|[2- Postfix](./postfix)|[3- Dovecot](./dovecot)|4- Postfixadmin|[5- PostfixMariaDB](./PostfixMariaDB)|[6- DovecotMariaDB](./DovecotMariaDB)  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./RelaySmtp)|[8- Depannage](./depannage)| [9- Selinux](./selinux)|[10- GnomeShell](./GnomeShell)|[11-Sauvegarde](./sauvegarde)|  
  
  
# 4. Postfixadmin  
## 4.1 Troisième partie (1/3).  
Postfixadmin permet de créer des comptes virtuels indépendamment des comptes locaux.  
Ces comptes virtuels sont crées à partir d'une base mysql (MariaDB).  
  
## 4.2 MariaDB  
Mise à jour mariadb en ajout dans les dépôts.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`  
`dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
`systemctl status  mariadb`  
Sécuriser  mariadb.  
Pour exemple, le password de root est X2m56AB50!.  
`mariadb-secure-installation`  
```vim  
Enter current password for root (enter for none):  
OK, successfully used password, moving on...  
Switch to unix_socket authentication [Y/n] n  
 ... skipping.  
You already have your root account protected, so you can safely answer 'n'.  
Change the root password? [Y/n] y  
New password: X2m56AB50!  
 ... Success!  
Remove anonymous users? [Y/n] y  
 ... Success!  
Disallow root login remotely? [Y/n] y  
 ... Success!  
Remove test database and access to it? [Y/n] y  
 - Dropping test database...  
 ... Success!  
 - Removing privileges on test database...  
 ... Success!  
Reload privilege tables now? [Y/n] y  
 ... Success!  
Cleaning up...  
All done!  
```  
## 4.3 Php.  
Installation php à partir du depot de remi.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.1.rpm`  
Choisir la version php 8.  
Le flux  du module PHP réinitialisés.  
`dnf module reset php`  
Activer le flux du module PHP: REMI-8.0.  
`dnf module enable php:remi-8.0`  
`dnf install -y php-fpm php-imap php-mbstring php-mysqlnd php-gd php-opcache php-json php-curl php-zip php-xml php-bz2 php-intl php-gmp php-pgsql`  
`systemctl enable --now php-fpm`  
  
## 4.4 Postfixadmin.  
### 4.4.1 Installation.  
Télécharger  PostfixAdmin  car il n’est pas dans la distribution Almalinux.  
`https://github.com/postfixadmin/postfixadmin/`  
Prendre la version la plus récente.  
`https://github.com/postfixadmin/postfixadmin/archive/refs/tags/postfixadmin-3.3.13.tar.gz`  
`wget -P /opt https://github.com/postfixadmin/postfixadmin/archive/refs/tags/postfixadmin-3.3.13.tar.gz`  
`tar -xvf /opt/postfixadmin-3.3.13.tar.gz -C /var/www/`  
`mv /var/www/postfixadmin-postfixadmin-3.3.13 /var/www/postfixadmin`  
`mkdir /var/www/postfixadmin/templates_c`  
`chmod 775 /var/www/postfixadmin/templates_c`  
`chown -R apache:apache /var/www/postfixadmin`  
### 4.4.2 Base de donnée.  
Créer la base de donnée postfixadmin  et son administrateur.  
Exemple, le mot de passe de postfixadmin est D51mAB59!  
`mysql -u root -p`  
```  
MariaDB [(none)]> create database postfixadmin;  
MariaDB [(none)]> grant all privileges on postfixadmin.* to 'postfixadmin'@'localhost'; identified by 'D51mAB59!';  
MariaDB [(none)]> flush privileges;  
MariaDB [(none)]>  exit  
```  
### 4.4.3 Configuration.  
`vi /var/www/postfixadmin/config.local.php`  
```  
<?php  
$CONF['configured'] = true;  
$CONF['database_type'] = 'mysql';  
$CONF['database_host'] = 'localhost';  
$CONF['database_port'] = '3306';  
$CONF['database_user'] = 'postfixadmin';  
$CONF['database_password'] = 'D51mAB49!';  
$CONF['database_name'] = 'postfixadmin';  
$CONF['encrypt'] = 'dovecot:BLF-CRYPT';  
```  
`chown apache:apache /var/www/postfixadmin/config.local.php`  
  
### 4.4.4 Apache(s).  
#### 4.4.4.1 Installation apache(s).  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
#### 4.4.4.2 Certificats.  
Vous avez besoin de créer un certificat auto-signé RSA.  
```  
/etc/ssl/certs/hermes.crt  
/etc/ssl/private/hermes.key  
/etc/ssl/certs/CA.crt  
```  
Voir [Certificats auto-signés ](/TemplateVM/wiki/Certificats)  
  
#### 4.4.4.3 Configuration.  
  
Reconfiguration personalisée de httpd.  
  - Dossier de configuration des sites.  
`mkdir /etc/httpd/sites-available`  
- Dossier des sites pris en compte par httpd.  
`mkdir /etc/httpd/sites-enable`  
- Déplacement du fichier par defaut ssl.conf.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available`  
- Configuration de httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```vim  
#Ajouter après "Listen 80" la ligne.  
listen 443  
# Ajouter à la fin du fichier.  
Include /etc/httpd/sites-enable  
```  
`vi /etc/httpd/sites-available/postfixadmin.conf`  
```vim  
#  Virtualhost écoutant sur le port 80  
    <VirtualHost *:80>  
        ## Nom du serveur auquel le vhost doit repondre  
        ServerName mail.ol26modk.com  
        ## redirection vers https  
        redirect permanent  /  https://mail.ol26modk.com/  
    </VirtualHost>  
  
    <VirtualHost *:443>  
        ## Nom du serveur auquel le vhost doit repondre  
        ServerName mail.ol26modk.com  
        ## mail du webmaster  
        ServerAdmin support@ol26modk.com  
        ## racine de fichiers des sites  
        DocumentRoot /var/www/postfixadmin/public/  
        ## fichiers lancement du site  
        DirectoryIndex index.php index.htm index.html  
  
        # les fichiers logs pour apache  
        CustomLog "/var/log/httpd/postfixadmin-access_log" combined  
        ErrorLog  "/var/log/httpd/postfixadmin-error_log"  
  
        # securité la plus forte  
        SSLProtocol all -SSLv2 -SSLv3  
        SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
        SSLHonorCipherOrder on  
  
        # dossiers ou se trouvent  vos certificats  
        # /etc/ssl liens vers /etc/pki/tls/  
        SSLCertificateFile   /etc/ssl/certs/hermes.crt  
        SSLCertificateKeyFile  /etc/ssl/private/hermes.key  
        #SSLCertificateChainFile  
        SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
         ## définition des droits sur le dossier  
        <Directory /var/www/postfixadmin/public/>  
         ## options choisies  
         Options +FollowSymLinks -Indexes  -ExecCGI  
         ## l'option none ne  permet pas  le htaccess dans un site  
         AllowOverride   all  
         ## on autorise tout le monde  
         # Require all granted  
         ## ordre pour les interdictions, autorisations  
        Order deny,allow  
         ## interdiction totale  
         Deny from all  
         ## autorise tout  
         Allow from all  
         ## autorise le group apache  
         #Allow  from group teacher  
         ## autorise les subnets  
         Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24 192.168.60.0/24  
         ## assurer le paramètre de sécurité supérieur des fichiers  
         Satisfy all  
         ## Find de la définitions des droits  
         </Directory>  
         ## Fin de la définition du vhost      
</VirtualHost>  
```  
Création du lien du fichier poweradmin.conf dans le dossier sites-enable.  
`ln -s /etc/httpd/sites-available/postfixadmin.conf /etc/httpd/sites-enable/postfixadmin.conf`  
  
`systemctl enable --now httpd`  
  
###  4.4.5 Url postfixadmin.  
Rappel:  
Serveur : mail.ol26modk.com  
Ip serveur : 192.168.60.41  
  
`https://mail.ol26modk.com/setup.php`  
L’invite vous demande de rentrer un mot de passe et d'ajouter   
le résultat dans `/var/www/postfixadmin/config.local.php`.  
```  
CONF['setup_password'] = '$2y$10$cCSbuQYJPIBmEMblC.74buPSaQCoif1pEsryadbH3XArn7nEmD7La';  
```  
  
`vi /var/www/postfixadmin/config.local.php`  
```vim  
<?php  
$CONF['configured'] = true;  
$CONF['database_type'] = 'mysql';  
$CONF['database_host'] = 'localhost';  
$CONF['database_port'] = '3306';  
$CONF['database_user'] = 'postfixadmin';  
$CONF['database_password'] = 'D51mAB49!';  
$CONF['database_name'] = 'postfixadmin';  
$CONF['encrypt'] = 'dovecot:BLF-CRYPT';  
CONF['setup_password'] = '$2y$10$cCSbuQYJPIBmEMblC.74buPSaQCoif1pEsryadbH3XArn7nEmD7La';  
```  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
