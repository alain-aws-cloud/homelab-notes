# Projet LAN/WAN et sécurité

## Objectif
Repenser le réseau d'une société fictive : segmenter deux sites (Paris et Le Havre), assurer la redondance et sécuriser les accès.

## Environnement
- Cisco Packet Tracer : switches de distribution 3560, switches d'accès, routeurs 2901
- VMware Workstation : deux pare-feu pfSense, serveurs web en DMZ (zone démilitarisée), supervision Nagios

![Maquette Packet Tracer, Paris et Le Havre](images/projet-topologie.png)

## Ce que j'ai fait
1. Plan d'adressage VLSM (masques de taille variable) : 10.10.0.0/16 pour Paris, 10.20.0.0/16 pour Le Havre.
2. 7 VLAN par site : Bureautique, Production, Serveurs, Wifi, Wifi Guest, Téléphonie, Management.
3. Routage inter-VLAN et HSRP sur les deux switches de distribution.
4. 6 ACL étendues : Bureautique, Production et Wifi ne joignent que les Serveurs ; Wifi Guest, Téléphonie et Management sont isolés.
5. EtherChannel LACP, DHCP Snooping et port-security sur les switches d'accès.
6. Cluster de deux pfSense avec CARP (adresse IP partagée entre pare-feu).
7. Proxy Squid et filtrage SquidGuard, serveurs web en DMZ, supervision Nagios avec alerte mail.

### Agrégation et sécurité des ports

![Résultat de show etherchannel summary](images/projet-etherchannel.png)

![Résultat de show port-security](images/projet-port-security.png)

### Haute disponibilité des pare-feu

PFSENSE-1 est maître sur les trois adresses virtuelles :

![Statut CARP du pare-feu maître](images/projet-carp-master.png)

PFSENSE-2 est en secours :

![Statut CARP du pare-feu de secours](images/projet-carp-backup.png)

Test de bascule : PFSENSE-1 éteint, PFSENSE-2 est passé maître tout seul, sans coupure vue par le client.

### Supervision
Panne provoquée volontairement en arrêtant Apache sur `srv-web` :

![Nagios signale le service HTTP en CRITICAL](images/projet-nagios-alerte.png)

## Commandes

| Commande | Rôle |
|----------|------|
| `ip routing` | Activer le routage sur un switch de niveau 3 |
| `vtp mode server` / `vtp mode client` | Diffuser les VLAN depuis un seul switch |
| `channel-group 1 mode active` | Agréger des liens en LACP |
| `ip dhcp snooping vlan 10,20,40,50,60` | Bloquer les serveurs DHCP non autorisés |
| `switchport port-security maximum 1` | N'autoriser qu'un appareil par port |
| `switchport port-security mac-address sticky` | Apprendre l'adresse MAC automatiquement |
| `switchport port-security violation restrict` | Bloquer l'intrus sans couper le port |
| `show standby brief` | Voir quel switch est actif en HSRP |

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| Serveurs injoignables | IP des interfaces Vlan30 et Vlan50 inversées après un copier-coller | `show running-config`, puis correction sur les deux switches |
| Un lien refuse de rejoindre l'EtherChannel | Lien déjà en service avant l'agrégation | Limite documentée ; au Havre, agrégation faite dès le départ |
| pfSense injoignable avec une IP correcte | Ordre des cartes réseau VMware différent de celui de pfSense | Réaffecter les VMnet |
| Le serveur Debian ne résout pas les noms | Port 53 bloqué sur l'interface DMZ | Règle autorisant le DNS vers le pare-feu |

## Ce que j'ai retenu
- Tester après chaque étape : une inversion d'adresses faite tôt se voit beaucoup plus tard.
- La redondance se prouve en provoquant une panne, pas en lisant la configuration.
- Un serveur exposé se place en DMZ, jamais directement dans le réseau interne.
