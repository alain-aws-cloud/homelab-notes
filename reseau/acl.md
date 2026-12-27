# ACL (Access Control List)

## Objectif
Filtrer le trafic sur un routeur Cisco avec des ACL standard et étendues, puis dépanner des ACL qui ne fonctionnent pas.

## Environnement
- Cisco Packet Tracer, activités guidées (topologies fournies par les exercices)

## Ce que j'ai fait

### 1. Limiter l'accès Telnet au routeur
Seul le PC (10.0.0.1) peut ouvrir une session Telnet sur le routeur.

![Topologie du TP ACL sur les lignes VTY](images/acl-vty-topologie.png)

| Commande | Rôle |
|----------|------|
| `access-list 99 permit host 10.0.0.1` | Autoriser une seule adresse source |
| `line vty 0 4` | Entrer dans les lignes d'accès distant |
| `access-class 99 in` | Appliquer l'ACL aux lignes VTY |

### 2. ACL standard nommée
Seul PC1 peut joindre le serveur de fichiers.

![Topologie du TP ACL standard nommée](images/acl-nommee-topologie.png)

| Commande | Rôle |
|----------|------|
| `ip access-list standard File_Server_Restrictions` | Créer l'ACL nommée |
| `permit host 192.168.20.4` | Autoriser PC1 |
| `deny any` | Refuser tous les autres |
| `ip access-group File_Server_Restrictions out` | Appliquer l'ACL en sortie d'une interface |

### 3. ACL étendues
PC1 n'accède au serveur qu'en FTP, PC2 qu'en HTTP. Le ping vers le serveur reste autorisé.

![Topologie du TP ACL étendues](images/acl-etendue-topologie.png)

| Commande | Rôle |
|----------|------|
| `access-list 100 permit tcp 172.22.34.64 0.0.0.31 host 172.22.34.62 eq ftp` | Autoriser le FTP depuis le réseau de PC1 |
| `access-list 100 permit icmp 172.22.34.64 0.0.0.31 host 172.22.34.62` | Autoriser le ping depuis le réseau de PC1 |
| `ip access-list extended HTTP_ONLY` | Créer l'ACL nommée pour PC2 |
| `permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www` | Autoriser le HTTP depuis le réseau de PC2 |
| `ip access-group 100 in` | Appliquer l'ACL en entrée, au plus près de la source |

### 4. Dépannage de trois ACL

![Topologie du TP de dépannage](images/acl-depannage-topologie.png)

| ACL | Erreur trouvée | Correction |
|-----|----------------|------------|
| `192_to_10` | Pas de `permit ip any any` à la fin : tout était bloqué | Ajouter la ligne |
| `10_to_172` | Appliquée en `out` au lieu de `in` | Changer le sens |
| `172_to_192` | `permit ip any any` placé avant le `deny` | Remettre les lignes dans l'ordre |

## Problèmes rencontrés
- ACL étendue bloquée à 60/100 : une ligne `permit tcp` sans `eq ftp` était restée dans l'ACL 100 et laissait passer tout le TCP. Je l'ai supprimée avec `no 10` dans `ip access-list extended 100`.

## Ce que j'ai retenu
- Une ACL se lit de haut en bas et s'arrête à la première ligne qui correspond : l'ordre compte.
- Il y a toujours un `deny` implicite à la fin.
- Une ACL standard ne regarde que la source ; une ACL étendue regarde aussi la destination, le protocole et le port.
