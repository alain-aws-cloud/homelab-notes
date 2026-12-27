# EtherChannel

## Objectif
Regrouper plusieurs liens physiques entre deux switches en un seul lien logique, pour le débit et la tolérance aux pannes.

## Environnement
- Cisco Packet Tracer : trois switches 2960, VLAN 10 et VLAN 20 (activité de cours)

![Topologie EtherChannel avec trois port-channels](images/etherchannel-topologie.png)

## Ce que j'ai fait

| Liaison | Ports | Méthode |
|---------|-------|---------|
| S1 – S2 | G0/1-2 | LACP (Link Aggregation Control Protocol) |
| S2 – S3 | Fa0/21-24 | PAgP (Port Aggregation Protocol, propriétaire Cisco) |
| S1 – S3 | Fa0/17-20 | Manuel |

J'ai ensuite réutilisé LACP dans mon [projet LAN/WAN](projet-lan-wan.md).

## Commandes

| Commande | Rôle |
|----------|------|
| `interface range g0/1-2` | Configurer plusieurs ports à la fois |
| `channel-group 1 mode active` | Agréger en LACP |
| `channel-group 2 mode desirable` | Agréger en PAgP |
| `channel-group 3 mode on` | Agréger sans négociation |
| `show etherchannel summary` | Vérifier l'état des groupes |

## Ce que j'ai retenu
- LACP est un standard, il fonctionne entre constructeurs ; PAgP est réservé à Cisco.
- Le mode `on` ne négocie rien : il doit être mis des deux côtés.
- Il vaut mieux prévoir l'agrégation dès le départ. Dans mon projet, un lien déjà en service n'a pas pu rejoindre le groupe après coup.
