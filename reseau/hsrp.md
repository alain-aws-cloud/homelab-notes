# HSRP (Hot Standby Router Protocol)

## Objectif
Garder une passerelle disponible quand un routeur tombe, avec une adresse IP virtuelle partagée par deux routeurs.

## Environnement
- Cisco Packet Tracer, activité guidée
- R1 (192.168.1.2) actif, R2 (192.168.1.3) en attente, IP virtuelle 192.168.1.1

![Topologie du TP HSRP](images/hsrp-topologie.png)

## Ce que j'ai fait
1. Configuration du groupe HSRP 1 sur l'interface G0/0 des deux routeurs.
2. Priorité plus haute sur R1 pour qu'il soit actif.
3. Changement de la passerelle de PC-A : l'IP virtuelle à la place de celle de R1.
4. Test : coupure du lien entre R1 et le switch, le ping vers l'extérieur continue.

## Commandes

| Commande | Routeur | Rôle |
|----------|---------|------|
| `standby 1 ip 192.168.1.1` | R1 et R2 | Définir l'IP virtuelle |
| `standby 1 priority 105` | R1 | Le rendre prioritaire (100 par défaut) |
| `standby 1 preempt` | R1 | Reprendre le rôle actif à son retour |
| `standby 1 track g0/1` | R1 | Baisser la priorité si le lien de sortie tombe |

## Problèmes rencontrés
- L'évaluation Packet Tracer est restée à 83 % (« Track Interface » marqué incorrect), alors que `show running-config` montrait la bonne configuration et que la bascule fonctionnait.

## Ce que j'ai retenu
- Les postes doivent avoir l'IP virtuelle comme passerelle, pas celle d'un routeur.
- Sans `track`, un routeur peut rester actif alors que son lien vers l'extérieur est coupé.
