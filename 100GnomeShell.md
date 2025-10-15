[HOME](../../TemplateVM/wiki/home)  
### Redhat10/Mail  
|[1- Network](./101Network)|[2- Postfix](./102Postfix)|[3- Dovecot](./103Dovecot)|[4- Postfixadmin](./104Postfixadmin)|[5- PostfixMariaDB](./105PostfixMariaDB)|[6- DovecotMariaDB](./106DovecotMariaDB)|  
|:---|:---|:---|:---|:---|:---|  
|[7- RelaySmtp](./107RelaySmtp)|[8- Troubleshoot](./108Troubleshooting)| [9- Selinux](./109Selinux)|10- GnomeShell|[11- Maintenance](./110Maintenance)||  
  
# 10. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/109GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove Firewalld.  
`dnf remove firewalld`  
