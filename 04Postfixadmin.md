  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Mail  
|[1- Network](./01Network)|[2- Postfix](./02Postfix)|[3- Dovecot](./03Dovecot)|4- Postfixadmin|[5- PostfixMariaDB](./05PostfixMariaDB)|[6- DovecotMariaDB](./06DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./07RelaySmtp)|[8- Troubleshoot](./08Troubleshooting)| [9- Selinux](./09Selinux)|[10- GnomeShell](./10GnomeShell)|[11- Backup](./11Backup)| |   
  
# 4. Postfixadmin  
## 4.1 Third part (1/3).  
Postfixadmin allows you to create virtual accounts independently of local accounts.  
These virtual accounts are created from a mysql database (MariaDB).  
  
## 4.2 MariaDB  
Mariadb update.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`  
`dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
`systemctl status  mariadb`  
Secure mariadb.  
Example, the root password is X2m56AB50!.  
`mariadb-secure-installation`  
```  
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
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.1.rpm`  
Choose php version 8.  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.0.  
`dnf module enable php:remi-8.0`  
`dnf install -y php-fpm php-imap php-mbstring php-mysqlnd php-gd php-opcache php-json php-curl php-zip php-xml php-bz2 php-intl php-gmp php-pgsql`  
`systemctl enable --now php-fpm`  
  
## 4.4 Postfixadmin.  
### 4.4.1 Installation.  
Download Postfixadmin as it is not in the Almalinux distribution.  
`https://github.com/postfixadmin/postfixadmin/`  
Take the most recent version.  
`https://github.com/postfixadmin/postfixadmin/archive/refs/tags/postfixadmin-3.3.13.tar.gz`  
`wget -P /opt https://github.com/postfixadmin/postfixadmin/archive/refs/tags/postfixadmin-3.3.13.tar.gz`  
`tar -xvf /opt/postfixadmin-3.3.13.tar.gz -C /var/www/`  
`mv /var/www/postfixadmin-postfixadmin-3.3.13 /var/www/postfixadmin`  
`mkdir /var/www/postfixadmin/templates_c`  
`chmod 775 /var/www/postfixadmin/templates_c`  
`chown -R apache:apache /var/www/postfixadmin`  
### 4.4.2 Database.  
Create the postfixadmin database and its administrator.  
Example, the postfixadmin password is "D51mAB49!".   
`mariadb -u root -p`  
```  
MariaDB [(none)]> create database postfixadmin;  
MariaDB [(none)]> grant all privileges on postfixadmin.* to 'postfixadmin'@'localhost' identified by 'D51mAB49\!';  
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
$CONF['dovecotpw'] = "/usr/bin/doveadm pw -r 12"; 
?>  
```  
`chown apache:apache /var/www/postfixadmin/config.local.php`  
  
### 4.4.4 Apache(s).  
#### 4.4.4.1 Installation apache(s).  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
  
Add apache to group  dovecot.  
`gpasswd -a apache dovecot`  

#### 4.4.4.2 Certificats.  
Certificates are already created.  
See [Dovecot - Create certificates](./03Dovecot) chapter 3.2   
```  
/etc/ssl/certs/hermes.crt  
/etc/ssl/private/hermes.key  
/etc/ssl/certs/CA.crt  
```  
Add permission apache.  
```  
chmod 400 /etc/pki/tls/private/*
chmod 400 /etc/pki/tls/certs/*
setfacl -R -m u:apache:r  /etc/pki/tls/private/hermes.key  
setfacl -R -m u:apache:r  /etc/pki/tls/certs/hermes.crt  
setfacl -R -m u:apache:r  /etc/pki/tls/certs/CA.crt 
```   
#### 4.4.4.3 Configure apache.  
  
Apache custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enabled`  
- Moved the default ssl.conf file.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl_ori.conf`  
```  
Be careful after update httpd.    
Update httpd restore `/etc/httpd/conf.d/ssl.conf`.    
`mv /etc/httpd/conf.d/ssl.conf  /etc/httpd/sites-available/ssl_ori.conf`
```
- Configure httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```   
#Add the line "Listen 443" after "Listen 80".  
Listen 80
Listen 443  
# Add  at the end of file.  
 Include /etc/httpd/sites-enabled  
```  
`vi /etc/httpd/sites-available/postfixadmin.conf`  
```  
                      #  Virtualhost écoutant sur le port 80  
    <VirtualHost *:80>  
                     ## Name of the server to which the VHOST must answer  
        ServerName mail.ol26modk.com  
                     ## Redirection to https  
        redirect permanent  /  https://mail.ol26modk.com/  
    </VirtualHost>  
  
    <VirtualHost *:443>  
                         # Name of the server to which the VHOST must answer  
        ServerName mail.ol26modk.com  
                         ## Webmaster's email  
        ServerAdmin support@ol26modk.com  
                        ## Site file root  
        DocumentRoot /var/www/postfixadmin/public/  
                         ## Site launch files  
        DirectoryIndex index.php index.htm index.html  
  
                         # Logs files for Apache  
        CustomLog "/var/log/httpd/postfixadmin-access_log" combined  
        ErrorLog  "/var/log/httpd/postfixadmin-error_log"  
  
                         # strongest security  
        SSLProtocol all -SSLv2 -SSLv3  
        SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
        SSLHonorCipherOrder on  
  
                         # files or are your certificates  
                          # /etc/ssl link to  vers /etc/pki/tls/  
        SSLCertificateFile   /etc/ssl/certs/hermes.crt  
        SSLCertificateKeyFile  /etc/ssl/private/hermes.key  
                           # SSLCertificateChainFile  
        SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
                         ## Definition of rights on the file  
        <Directory /var/www/postfixadmin/public/>  
                         ##  Options chosen  
         Options +FollowSymLinks -Indexes  -ExecCGI  
                         ## The none option does not allow htaccess in a site  
         AllowOverride   all  
                        ## We allow everyone  
                        # Require all granted  
                       ##  Order for prohibitions, authorizations  
        Order deny,allow  
                       ## total prohibition   
         Deny from all  
                      ## authorizes everything  
         Allow from all  
                     ## Authorizes Group Apache  
                     #Allow  from group teacher  
                      ## Authorizes subnets  
         Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24 192.168.60.0/24  
                     ## Ensure the higher security parameter of the files  
         Satisfy all  
                     ## Find of rights definitions  
         </Directory>  
                     ## End of the definition of VHOST  
</VirtualHost>  
```  
Create the link of the postfixadmin.conf file in the sites-enabled folder.  
`ln -s /etc/httpd/sites-available/postfixadmin.conf /etc/httpd/sites-enabled/postfixadmin.conf`  
  
`systemctl enable --now httpd`  

Selinux command.  
`setsebool -P domain_kernel_load_modules 1`  
`systemctl restart httpd`  


  
###  4.4.5 Url postfixadmin.  
Reminder:  
Server name : `mail.ol26modk.com`  
IP : `192.168.60.41`  
 
With a web browser.   
`https://mail.ol26modk.com/setup.php`  
  
 -------- selinux or not selinux ----------------------  
Selinux warnings show in log with
the `journalctl -f` command.  
These warnings are ignored because selinux = permissive.   
To stop seeing these warnings.  
`dnf remove setroubleshoot`  
Don't forget to install setroubleshoot with selinux=enforcing.   

Selinux is permissive and setroubleshoot is installed.    
Allow this access for now by executing.  
`ausearch -c 'doveadm' --raw | audit2allow -M my-doveadm`  
`semodule -i my-doveadm.pp`  
`ausearch -c 'doveconf' --raw | audit2allow -M my-doveconf`  
`semodule -i my-doveconf.pp`  
`ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm`  
`semodule -i my-phpfpm.pp`  
Close web broswer and reopen it.  
 ------------ selinux or not selinux ----------    
  
`https://mail.ol26modk.com/setup.php`  
Example.Generate setup password: `641fqAB4d`   

The prompt asks you to enter a password and add   
the result in `/var/www/postfixadmin/config.local.php`.  
```  
$CONF['setup_password'] = '$2y$10$cCSbuQYJPIBmEMblC.74buPSaQCoif1pEsryadbH3XArn7nEmD7La';  
```  
  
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
$CONF['dovecotpw'] = "/usr/bin/doveadm pw -r 12"; 
$CONF['setup_password'] = '$2y$10$cCSbuQYJPIBmEMblC.74buPSaQCoif1pEsryadbH3XArn7nEmD7La';  
?>  
```  
Refresh web browser.  
Example. Add SuperAdmin Account.  
Setup password: `641fqAB4d`.  
Administrator: `<your username>@ol26modk.com` and  Password:`Animals26`.   
  
Close web browser et reopen it with `https://mail.ol26modk.com`.     
Login:`<your username>@ol26modk.com` and password :`Animals26`.  
  
------------ selinux or not selinux ----------  
Selinux warnings show in log with
the `journalctl -f` command.  
These warnings are ignored because selinux = permissive.   
To stop seeing these warnings.  
`dnf remove setroubleshoot`  
Don't forget to install setroubleshoot with selinux=enforcing. 
  
Selinux is permissive and setroubleshoot is installed.    
Allow this access for now by executing.  
`semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/postfixadmin/templates_c'`  
`restorecon -v '/var/www/postfixadmin/templates_c'`  
`setsebool -P httpd_unified 1`  
`ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm`  
`semodule -i my-phpfpm.pp`  
  
Close web broswer and reopen it.  
------------ selinux or not selinux ----------  
  
`https://mail.ol26modk.com`    
 Login:`<your username>@ol26modk.com` and password :`Animals26`.  
 





