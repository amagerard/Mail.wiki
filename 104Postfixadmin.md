  
[HOME](../../TemplateVM/wiki/home)  
### RedHat10/Mail  
|[1- Network](./101Network)|[2- Postfix](./102Postfix)|[3- Dovecot](./103Dovecot)|4- Postfixadmin|[5- PostfixMariaDB](./105PostfixMariaDB)|[6- DovecotMariaDB](./106DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./107RelaySmtp)|[8- Troubleshoot](./108Troubleshooting)| [9- Selinux](./109Selinux)|[10- GnomeShell](./100GnomeShell)|[11- Maintenance](./110Maintenance)| |  
  
# 4. Postfixadmin  
## 4.1 Part Three (1/3).  
Postfixadmin allows you to create virtual accounts independently of local accounts.  
These virtual accounts are created from a mysql database (MariaDB).  
  
## 4.2 MariaDB.  
  
It is the version MariaDB 12.3.4  
Preferably choose the LTS versions of MariaDB.  
Mariadb update added to the repositories.  
  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash -s  -- --mariadb-server-version=12.3`  
  
  
`dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
  
  
Secure mariadb.  
Example, the root password is `X2m56AB50!`.  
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
Root password required.  
`mariadb -u root -p mysql`  
Enter.  
`alter user 'root'@'localhost' identified by 'X2m56AB50!';`  
`exit`  
  
## 4.3 Php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-10.2.rpm`  
`dnf update`  
Choose php version 8.6  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.6.  
`dnf module enable php:remi-8.6`  
`dnf install -y php-fpm php-mbstring php-mysqlnd php-gd php-opcache php-json php-curl php-zip php-xml php-bz2 php-intl php-gmp php-pgsql php-cli `  
`systemctl enable --now php-fpm`  
  
## 4.4 Postfixadmin.  
__Warning__.  
As of November 24, 2026, this tutorial is valid for PostfixAdmin version 4.0.7 and Red Hat 10.3.  
However, there is no guarantee that it will work for future versions of PostfixAdmin.  
  
### 4.4.1 Installation.  
Change root PATH.  
`vi /root/.bashrc`  
```  
export PATH=$PATH:"/usr/local/bin:/usr/local/sbin"  
```  
Log out of the root session.  
log in to the root session.  
  
Installation nginx.  
`dnf install nginx`  
Delete IPv6 and change root .  
`vi /etc/nginx/nginx.conf`  
```  
  listen 80;  
  # listen       [::]:80;  
   root       /var/www/postfixadmin/public;  
```  
`systemctl enable --now   nginx`  
  
Change apache group by nginx.  
`cd /var/lib/php`  
`chgrp -R nginx opcache`  
`chgrp -R nginx  session`  
`chgrp -R nginx wsdlcache`  
  
  
Change user and group by nginx.  
`vi /etc/php-fpm.d/www.conf`  
```  
user : nginx  
group : nginx  
```  
Restart php-fpm and nginx services.  
`systemctl restart php-fpm`  
`systemctl restart nginx`  
  
  
Download Postfixadmin.  
`https://github.com/postfixadmin/postfixadmin/`  
The version is Postfixadmin v4.0.7.  
  
`wget -P /opt https://github.com/postfixadmin/postfixadmin/archive/refs/tags/v4.0.7.tar.gz`  
`tar -xvf /opt/v4.0.7.tar.gz -C /var/www/`  
`mv /var/www/postfixadmin-4.0.7 /var/www/postfixadmin`  
`mkdir /var/www/postfixadmin/templates_c`  
`chmod 775 /var/www/postfixadmin/templates_c`  
`chown -R nginx:nginx /var/www/postfixadmin`  
  
Install PHP Composer Globally;  
`cd /var/www/postfixadmin`  
`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`  
`php composer-setup.php --install-dir=/usr/local/bin --filename=composer`  
`composer update`  
`composer update --lock`  
`rm composer-setup.php`  
  
  
Installing libraries  
`cd /var/www/postfixadmin`  
`chmod +x install.sh`  
`./install.sh`  
` chown -R nginx:nginx /var/www/postfixadmin`  
  
### 4.4.2 Database.  
Create the postfixadmin database and its administrator.  
Example, the postfixadmin password is "D51mAB49!".  
`mariadb -u root -p`  
```  
create database postfixadmin;  
grant all privileges on postfixadmin.* to 'postfixadmin'@'localhost' identified by 'D51mAB49!';  
flush privileges;  
exit  
```  
Check password.  
`mariadb -u postfixadmin  -p  postfixadmin`  
  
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
$CONF['configured'] = true;  
?>  
```  
`chown nginx:nginx /var/www/postfixadmin/config.local.php`  
  
  
Generate the setup superadmin password.  
Example:  
Ip mail server: 192.168.60.41.  
Name server: mail.ol26modk.com.  
Admin password: 641fqAB4d.  
  
`http://mail.ol26modk.com/setup.php`  
Generate setup_password.  
Setup password : 641fqAB4d  
Setup Password : 641fqAB4d  
```  
$CONF['setup_password'] = '$2y$12$FaaL/8RkWOtz45YPj0Irqebkds2miG1.0YFdipASVQzmgvBCAKpX.';  
```  
Add this line in  `/var/www/postfixadmin/config.local.php`  
  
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
$CONF['configured'] = true;  
$CONF['setup_password'] = '$2y$12$FaaL/8RkWOtz45YPj0Irqebkds2miG1.0YFdipASVQzmgvBCAKpX.';  
?>  
```  
### 4.4.4 NGINX (SSL).  
#### 4.4.4.1 Add nginx to dovecot group.  
  
`gpasswd -a nginx dovecot`  
  
#### 4.4.4.2 Certificats.  
Certificates are already created.  
See [Dovecot - Create certificates](./103Dovecot) chapter 3.2  
```  
/etc/ssl/certs/hermes-ecc.crt  
/etc/ssl/private/hermes-ecc.key  
/etc/ssl/certs/CA-ecc.crt  
```  
Add permission nginx.  
```  
chmod 400 /etc/pki/tls/private/CA-ecc.key  
chmod 400 /etc/pki/tls/private/hermes-ecc.key  
chmod 400 /etc/pki/tls/certs/CA-ecc.crt  
chmod 400 /etc/pki/tls/certs/hermes-ecc.crt  
setfacl  -m u:nginx:rx  /etc/pki/tls/private/hermes-ecc.key  
setfacl  -m u:nginx:rx  /etc/pki/tls/certs/hermes-ecc.crt  
setfacl  -m u:nginx:rx  /etc/pki/tls/certs/CA-ecc.crt  
```  
#### 4.4.4.3 Configure nginx.  
  
Nginx custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/nginx/sites-available`  
- Folder of sites taken into account by nginx.  
`mkdir /etc/nginx/sites-enabled`  
- Folder postfixadmin logs.   
`mkdir /var/log/nginx/postfixadmin`  
  
- Configure nginx.conf.  
Edit nginx.conf  
Before making a backup of your nginx.conf.  
` cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_http`  
Erase nginx.conf.  
` > /etc/nginx/nginx.conf`  
Edit nginx.conf.  
`vi /etc/nginx/nginx.conf`  
```  
# For more information on configuration, see:  
#   * Official English Documentation: http://nginx.org/en/docs/  
#   * Official Russian Documentation: http://nginx.org/ru/docs/  
  
user nginx;  
worker_processes auto;  
error_log /var/log/nginx/error.log;  
pid /run/nginx.pid;  
  
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.  
include /usr/share/nginx/modules/*.conf;  
  
events {  
    worker_connections 1024;  
}  
  
http {  
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '  
                      '$status $body_bytes_sent "$http_referer" '  
                      '"$http_user_agent" "$http_x_forwarded_for"';  
  
    access_log  /var/log/nginx/access.log  main;  
  
# -- nginx paranoia--  
  
    client_body_buffer_size 1k;  
    client_max_body_size    1k;  
    large_client_header_buffers 2 1k;  
  
  
    # Prevent clickjacking attacks  
    add_header X-Frame-Options "SAMEORIGIN" always;  
  
    # Add an HSTS header to your nginx server  
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; always";  
  
    # Cross-site scripting protection  
    add_header X-XSS-Protection "1; mode=block";  
  
    # Prevention of MIME confusion-based attacks  
    add_header X-Content-Type-Options "nosniff" always;  
  
    #  Hide X-Powered-By header  
    proxy_hide_header X-Powered-By;  
  
    # Referrer policy  
    add_header Referrer-Policy "origin-when-cross-origin" always;  
  
    #--End  nginx paranoia --  
  
    server_tokens      off;  
    sendfile            on;  
    tcp_nopush          on;  
    tcp_nodelay         on;  
    keepalive_timeout   65;  
    types_hash_max_size 4096;  
  
    include             /etc/nginx/mime.types;  
    default_type        application/octet-stream;  
  
    # Load modular configuration files from the /etc/nginx/conf.d directory.  
    # See http://nginx.org/en/docs/ngx_core_module.html#include  
    # for more information.  
    include /etc/nginx/conf.d/*.conf;  
    include /etc/nginx/sites-enabled/*;  
}  
```  
Edit postfixadmin.conf.  
` vi /etc/nginx/sites-available/postfixadmin.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
server {  
         listen       80;  
         server_name  hermes.ol26modk.com;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
         }  
## Settings for a TLS enabled server.  
  
server {  
         listen       443 ssl;  
         http2 on;  
         server_name  hermes.ol26modk.com;  
         root         /var/www/postfixadmin/public;  
  
         access_log /var/log/nginx/postfixadmin/access.log;  
         error_log  /var/log/nginx/postfixadmin/error.log;  
  
         index  index.php index.html;  
  
         ssl_certificate "/etc/ssl/certs/hermes-ecc.crt";  
         ssl_certificate_key "/etc/ssl/private/hermes-ecc.key";  
         ssl_protocols     TLSv1.3;  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers off;  
  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  postfixadmin  
  
         location / {  
         try_files $uri $uri/ /index.php;  
         allow 127.0.0.1;  
         allow 192.168.20.0/24;  
         allow 192.168.80.0/24;  
         allow 192.168.60.41; # IP mail server  
         deny all;  
         }  
  
### Connecting NGINX to PHP FPM  
         location ~ ^/(.+\.php)$ {  
         try_files $uri =404;  
         fastcgi_pass unix:/run/php-fpm/www.sock;  
         fastcgi_index index.php;  
         fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
         include /etc/nginx/fastcgi_params;  
         }  
  
# Block wget user agent  
         if ($http_user_agent ~* (wget|curl) ) {  
         return 403;  
         }  
  
# block access to files starting with.  
         if ($request_uri ~* "\.\.") {  
         return 403;  
         }  
  
         location ~ /\. {  
         deny all; access_log off;  
         log_not_found off;  
         }  
  
         error_page 404 /404.html;  
         location = /40x.html {  
         }  
  
         error_page 500 502 503 504 /50x.html;  
         location = /50x.html {  
         }  
  
         charset utf8;  
 }  
```  
Create the link of the postfixadmin.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/postfixadmin.conf /etc/nginx/sites-enabled/postfixadmin.conf`  
  
`systemctl restart nginx`  
  
###  4.4.5 Url postfixadmin.  
Reminder:  
Mail server name : `mail.ol26modk.com`  
IP : `192.168.60.41`  
  
With a web browser.  
`https://mail.ol26modk.com/setup.php`  
  
Example: superadmin password: `641fqAB4d`  
  
Login with setup_password.  
Setup password: `641fqAB4d`.  
  
Add Superadmin Account.  
Setup Password: `641fqAB4d`  
Administrator: `<your username>@ol26modk.com` and  Password:`Animals26`.  
  
  
Close web browser et reopen it with `https://mail.ol26modk.com`.  
Login:`<your username>@ol26modk.com` and password :`Animals26`.  
  
  
### 4.4.6 admin mail.  
Choose an local user.  
Example : teacher@ol26modk.com  
This user will receive all messages from root.  
`vi /etc/aliases`  
```  
# Person who should get root's mail  
root:   teacher  
```  
For valid aliases.  
`newaliases`  
`systemctl restart postfix`  
  
Check:  
`echo "test mail" |mail -s "Hello me again" root@localhost`  
  
  
Add the administrator's email address to config.local.php.  
  
`vi /var/www/postfixadmin/config.local.php`  
```  
$CONF["admin_email"] = "teacher <teacher@ol26modk.com>";  
```  
  
`systemctl restart nginx`  
`systemctl restart php-fpm`  
  
  
### 4.4.7 Postfixadmin.  
`https://mail.ol26modk.com`  
Login : `teacher@ol26modk.com`  
Password: `Animals26`  
  
  
  
  
  
  
  
  
  
  
