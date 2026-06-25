# Guide de dépannage — 10 problèmes réels résolus

## 1. bind9.service refuse systemctl enable
Cause : bind9 est un alias, le vrai service s'appelle named.
Solution : sudo systemctl enable named

## 2. dig et nslookup introuvables
Solution : sudo apt install dnsutils -y

## 3. DHCP Permission denied sur dhcp-key.conf
Cause : AppArmor bloque dhcpd dans /etc/bind/
Solution : copier la clé dans /etc/dhcp/dhcp-key.conf

## 4. dhcp-key.conf inaccessible par bind
Solution : sudo chown root:bind /etc/bind/dhcp-key.conf

## 5. Client Linux DHCPNAK en boucle
Cause : ancien bail 192.168.56.x sur disque
Solution : sudo rm -f /var/lib/dhcp/dhclient.leases && sudo dhclient -v enp0s3

## 6. Client Windows DHCPNAK en boucle
Cause : serveur DHCP VirtualBox résiduel sur 192.168.56.100
Solution : VBoxManage dhcpserver remove --network="HostInterfaceNetworking-..."

## 7. DDNS SERVFAIL — permission denied sur .jnl
Cause 1 : répertoire zones non accessible en écriture par bind
Cause 2 : AppArmor bloque l'écriture
Solution : sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.named

## 8. DDNS FAILED — Has an address record but no DHCID
Cause : enregistrement A statique sans DHCID dans la zone
Solution : nsupdate delete clientu-VirtualBox.corp.local A

## 9. allow-recursion redéfini
Cause : directive en double dans named.conf.options
Solution : supprimer l'ancienne occurrence

## 10. Terminal client Linux invisible
Cause : absence des VirtualBox Guest Additions
Solution : sudo apt install virtualbox-guest-utils virtualbox-guest-x11 -y
