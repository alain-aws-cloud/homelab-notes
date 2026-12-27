# Lab Linux boot.local

## Objectif
Construire un petit réseau d'entreprise entièrement sous Linux : routeur, DHCP, DNS, web, FTP et supervision.

## Environnement
VMware Workstation, réseau interne 172.16.16.0/24, domaine `boot.local`.

| Machine | Rôle | IP |
|---------|------|----|
| routeur | NAT, pare-feu UFW | 172.16.16.250 |
| srv-dhcp | isc-dhcp-server | 172.16.16.251 |
| srv-dns | BIND9 | 172.16.16.252 |
| srv-web | Apache2, vsftpd, Samba | 172.16.16.253 |
| srv-nagios | Nagios Core 4.5.0, syslog-ng | 172.16.16.254 |
| client | Linux Mint | DHCP |

## Ce que j'ai fait

### Routeur
Partage de la connexion Internet avec iptables :

![Règle MASQUERADE dans iptables](images/nat-iptables.png)

### DNS
Zone directe et zone inverse pour `boot.local` :

![Zone directe boot.local](images/dns-zone.png)

### Web et FTP
Deux sites Apache (`intra.boot.local` et `ftp.boot.local`) et un serveur FTP où chaque utilisateur est enfermé dans son dossier (chroot).

![Connexion FTP réussie](images/ftp-test.png)

### Supervision
Nagios compilé depuis les sources, avec un agent NRPE (Nagios Remote Plugin Executor) sur les serveurs :

![Agent NRPE actif sur srv-web](images/nrpe-status.png)

Les cinq hôtes surveillés répondent :

![Hôtes surveillés dans Nagios](images/nagios-hotes.png)

## Commandes

| Commande | Rôle |
|----------|------|
| `iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE` | Faire sortir le réseau interne par le routeur |
| `iptables-save > /etc/iptables/rules.v4` | Enregistrer les règles |
| `sysctl -p` | Appliquer `net.ipv4.ip_forward=1` |
| `nslookup srv-dhcp.boot.local` | Tester la résolution de noms |
| `a2ensite intra.boot.local` | Activer un site Apache |
| `nagios -v /usr/local/nagios/etc/nagios.cfg` | Vérifier la configuration avant de redémarrer |

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| Règles NAT perdues au redémarrage | `iptables-persistent` n'était pas installé | L'installer et enregistrer les règles |
| Passerelle et DNS perdus sur srv-dhcp | Réglage graphique non persistant | Passer par un fichier Netplan |
| Alerte de permissions Netplan | Fichier lisible par tous | `chmod 600` sur le fichier YAML |

## Ce que j'ai retenu
- Toujours redémarrer une machine pour vérifier que la configuration tient.
- Le fichier réseau change selon le système : Netplan sur Ubuntu, `/etc/network/interfaces` sur Debian.
- Le FTP envoie les mots de passe en clair : à garder pour un labo, sinon SFTP ou FTPS.
