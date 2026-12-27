# Active Directory : projet TSSR.AD

## Objectif
Monter l'infrastructure Windows Server d'une société fictive multi-sites : annuaire, fichiers, droits d'accès et continuité de service.

## Environnement
- VMware Workstation, réseau 192.168.10.0/24, domaine `TSSR.AD`
- DC1 et DC2 (contrôleurs de domaine), FS-Paris et FS-Le Havre (serveurs de fichiers), un client Windows 10
- Projet de formation à trois : chacun a monté l'infrastructure de son côté, puis nous avons gardé la meilleure version. Les scripts de création des OU et des utilisateurs ont été écrits par un camarade.

## Ce que j'ai fait

### Annuaire et DNS
Forêt créée sur DC1, DC2 ajouté comme second contrôleur. Les OU (unités d'organisation) séparent utilisateurs, ordinateurs, groupes et administration.

![OU du domaine TSSR.AD](images/ad-ou.png)

Les deux contrôleurs répondent aux requêtes DNS :

![Test DNS sur DC1 et DC2](images/dns.png)

### Groupes et droits
Modèle AGDLP : les comptes vont dans des groupes globaux, eux-mêmes dans des groupes de domaine local, qui reçoivent les permissions. Test avec un utilisateur qui n'est pas de la Direction :

![Accès refusé au partage Direction](images/acces-refuse.png)

### GPO (stratégie de groupe)
Les lecteurs réseau sont montés automatiquement selon le groupe de l'utilisateur.

![GPO de mappage des lecteurs](images/gpo-lecteurs.png)

### Quotas et réplication
100 Mo par dossier personnel : la copie d'un fichier de 5,28 Go est bloquée.

![Quota dépassé](images/quota.png)

Les dossiers sont répliqués entre les deux sites avec DFS (Distributed File System).

![Groupe de réplication DFS](images/dfs.png)

### Basculement DHCP
DHCP arrêté sur DC1 : FS-Le Havre (192.168.10.6) prend le relais et distribue l'adresse.

![Bail distribué par le serveur de secours](images/dhcp-bascule.png)

## Commandes

| Commande | Rôle |
|----------|------|
| `Install-ADDSForest -DomainName TSSR.AD -InstallDNS` | Créer la forêt et le domaine |
| `dcdiag` | Diagnostiquer un contrôleur de domaine |
| `repadmin /replsummary` | Vérifier la réplication |
| `Resolve-DnsName TSSR.ad -Server 192.168.10.4` | Interroger un serveur DNS précis |
| `Set-SmbShare -Name "Home$" -FolderEnumerationMode AccessBased` | Masquer les dossiers non autorisés |
| `New-FsrmAutoQuota` | Appliquer un quota aux nouveaux dossiers |
| `Stop-Service DHCPServer` | Arrêter le DHCP pour tester la bascule |

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| Erreur à la promotion de DC2 | Compte administrateur local utilisé | Utiliser le compte du domaine, `TSSR\Administrateur` |
| Client sans accès à Internet | Option DHCP 003 (passerelle) oubliée | L'ajouter aux options de l'étendue |
| « Expression évaluée fausse » sur le partage `Home$` | Blocage de l'interface graphique | Passer par PowerShell |

## Ce que j'ai retenu
- L'administrateur local d'une machine et l'administrateur du domaine sont deux comptes différents.
- Entre les droits NTFS et les droits de partage, c'est le plus restrictif qui l'emporte.
- Une bascule se teste en arrêtant vraiment le service principal.
