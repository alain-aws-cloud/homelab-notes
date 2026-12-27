# NAT (Network Address Translation)

## Objectif
Rendre un serveur interne joignable depuis Internet avec la NAT statique, puis donner accès à Internet à un réseau privé avec la NAT dynamique.

## Environnement
- Cisco Packet Tracer, activités guidées. Les adresses « publiques » sont celles des exercices.

## Ce que j'ai fait

### 1. NAT statique
Sans NAT, Server1 (172.16.16.1) est injoignable depuis l'extérieur. Une fois la traduction en place, il répond au ping et en web sur 64.100.50.1.

![Topologie du TP NAT statique](images/nat-statique-topologie.png)

| Commande (sur R1) | Rôle |
|-------------------|------|
| `ip nat inside source static 172.16.16.1 64.100.50.1` | Associer l'adresse interne à l'adresse publique |
| `ip nat inside` | Marquer l'interface côté réseau interne (G0/0) |
| `ip nat outside` | Marquer l'interface côté Internet (S0/0/0) |

### 2. NAT dynamique avec un pool
Le réseau 172.16.0.0/16 sort avec les adresses d'un pool configuré sur R2.

![Topologie du TP NAT dynamique](images/nat-dynamique-topologie.png)

| Commande (sur R2) | Rôle |
|-------------------|------|
| `access-list 1 permit 172.16.0.0 0.0.255.255` | Définir les adresses à traduire |
| `ip nat pool NAT-POOL1 209.165.76.196 209.165.76.199 netmask 255.255.255.252` | Créer le pool |
| `ip nat inside source list 1 pool NAT-POOL1` | Lier l'ACL au pool |
| `show ip nat translations` | Afficher les traductions |

## Problèmes rencontrés
- J'avais tapé l'`access-list 1` sur R1 au lieu de R2. Toute la configuration NAT doit être sur le routeur frontière.

## Ce que j'ai retenu
- NAT statique : une adresse interne pour une adresse publique fixe, utile pour un serveur.
- NAT dynamique : les adresses du pool sont prêtées, donc le nombre d'accès simultanés est limité par la taille du pool.
- Il faut toujours marquer les interfaces `inside` et `outside`.
